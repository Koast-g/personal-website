---
title: "Quality"
kind: "UniCab, CSC-324, Advanced, Engineering"
contribution:
  - who: "Me"
    text: "My role was to establish the intended behavior, design the data access rules, guide the implementation, and verify that the resulting system followed the requirements."
  - who: "Claude Code"
    kind: "ai"
    text: "Claude Code played a significant part in implementing much of the SQL and test code."
---

## Engineering strengths

I believe one of the strongest aspects of UniCab’s codebase is that many of our important engineering decisions were made with security and data integrity in mind. All 90 functions in our migrations set a fixed `search_path`, which stops anyone from slipping their own tables or functions in ahead of the real ones. Of those functions, 59 run with the database owner’s permissions (`SECURITY DEFINER`), and 31 run with the user’s own permissions (`SECURITY INVOKER`), so Row-Level Security (RLS) still applies to them. Our functions also prevent unauthenticated users from accessing protected operations and other users’ private information. For instance, `get_ride_counts` returns only the two ride counts rather than revealing individual users’ bookings.

Furthermore, many important rules are enforced in the database rather than left to the front end. This ensures that every request, and any future interface, follows the same rules. We also designed functions that preserve data consistency. For instance, `delete_my_account` performs the necessary checks before making any changes, then completes the deletion, so a failed step changes nothing. We also accounted for situations where multiple users act simultaneously: withdrawing a request and accepting it both lock the same database row, which prevents conflicting operations.

We also paid attention to performance and to making sure backend changes would not break the app. For example, we used cursor-based pagination, so rides aren’t skipped or repeated when students browse through multiple pages. We also set limits on how many rides can be loaded at once. When updating the backend, we made new parameters optional and added new columns at the end of query results, so that existing front-end code would continue working without needing immediate changes. Documentation is another strength: 86 of our 90 functions have a comment explaining what they do, and every one of my migrations begins by explaining why it exists. All 14 of my migrations also have corresponding rollback files. Finally, automated GitHub Actions checks help catch problems during development and verify that the database can be rebuilt from the migration files.

### Least privilege: `get_ride_counts`

Ride counts show on every student's profile, but Row-Level Security hides other students' bookings from the app. So the count runs inside the database with the owner's rights (`security definer`), under an empty `search_path` so nothing can be slipped in ahead of the real tables. Logged-out visitors can't call it. All 90 functions in our migrations pin their `search_path` this way.

```sql {linenos=inline,linenostart=27}
-- get_ride_counts(p_user_id)
--   What: how many rides p_user_id has given (as the driver) and taken (as a
--         rider), counting only rides that have left, weren't cancelled and
--         had an accepted booking.
--   Who:  any signed-in student, about any student.
--   Parameters:
--     p_user_id  the student whose profile is shown.
--   Returns: one row (rides_given, rides_taken). Both are 0 for a student with
--            no such rides, or for an id that isn't a student.
--   Why security definer: the counts include bookings RLS hides from the
--         caller (another student's). It hands back only the two numbers.
create or replace function public.get_ride_counts(p_user_id uuid)
returns table (rides_given integer, rides_taken integer)
language sql
stable
security definer
set search_path = ''
as $$
  with trips as (
    -- Rides the student posted that someone joined: on an offer they drove,
    -- on a request they rode.
    select r.post_type = 'offer' as drove
    from public.rides r
    where r.creator_id = p_user_id
      and r.departure_time < now()
      and r.status <> 'cancelled'
      and exists (select 1 from public.bookings b
                  where b.ride_id = r.id and b.status = 'accepted')
    union all
    -- Rides others posted where the student's booking was accepted: on an
    -- offer they rode, on a request they drove.
    select r.post_type = 'request'
    from public.bookings b
    join public.rides r on r.id = b.ride_id
    where b.user_id = p_user_id
      and b.status = 'accepted'
      and r.departure_time < now()
      and r.status <> 'cancelled'
  )
  select (count(*) filter (where drove))::integer,
         (count(*) filter (where not drove))::integer
  from trips;
$$;

revoke execute on function public.get_ride_counts(uuid) from public, anon;
grant execute on function public.get_ride_counts(uuid) to authenticated;
```

### Deleting an account without breaking anyone's ride: `delete_my_account`

Three checks come before anything is deleted: the student is signed in, typed DELETE, and has already removed their photo. Their seats on other students' rides go back through `cancel_booking`, the same path as tapping Leave, instead of a second copy of the seat logic. All of it is one transaction, so if any step fails, nothing changes.

```sql {linenos=inline,linenostart=33}
-- delete_my_account(p_confirm)
--   What: deletes the signed-in student's account and everything it owns (see
--         above), after giving back their seats on other students' upcoming
--         rides.
--   Who:  signed-in students, for their own account only (it uses auth.uid()).
--   Parameters:
--     p_confirm  must be the word DELETE (spaces and letter case don't matter),
--                which the student types to confirm.
--   Returns: nothing. Once it succeeds, the app signs out.
--   Errors: 'Not signed in'; 'Type DELETE to confirm'; 'Remove your profile
--           photo first' while a file is still in their avatars folder.
--   Why security definer: it deletes the caller's row in auth.users, which
--         students can't touch, and reads storage.objects. Every step is
--         limited to auth.uid().
create or replace function public.delete_my_account(p_confirm text)
returns void
language plpgsql
security definer
set search_path = ''
as $$
declare
  v_me uuid := auth.uid();
  v_booking uuid;
begin
  if v_me is null then
    raise exception 'Not signed in' using errcode = '42501';
  end if;

  if upper(btrim(coalesce(p_confirm, ''))) <> 'DELETE' then
    raise exception 'Type DELETE to confirm';
  end if;

  if exists (
    select 1 from storage.objects
    where bucket_id = 'avatars' and name like v_me::text || '/%'
  ) then
    raise exception 'Remove your profile photo first';
  end if;

  -- Give back their seats on rides that are still on and haven't finished
  -- (the way back of an older round trip ride can still be ahead).
  for v_booking in
    select b.id
    from public.bookings b
    join public.rides r on r.id = b.ride_id
    where b.user_id = v_me
      and b.status = 'accepted'
      and r.status in ('open', 'full')
      and coalesce(r.return_time, r.departure_time) > now()
  loop
    perform public.cancel_booking(v_booking);
  end loop;

  -- Deleting the sign-in account deletes the profile, and the profile's
  -- "on delete cascade" links delete everything else.
  delete from auth.users where id = v_me;
end;
$$;

revoke execute on function public.delete_my_account(text) from public, anon;
grant execute on function public.delete_my_account(text) to authenticated;
```

### Two taps at once: `withdraw_request`

`for update` locks the booking row before anything is checked. The driver's Accept locks the same row, so a rider withdrawing and a driver accepting the same request can't both go through: whichever comes second sees the first one's result. Who owns the booking comes from `auth.uid()`, never from what the app sends.

```sql {linenos=inline,linenostart=87}
-- withdraw_request(p_booking_id)
--   What: the rider pulls their own still-pending request (the "Withdraw" button
--         in the Requests window). Marks the booking 'withdrawn'.
--   Who:  only the person who made the booking, and only while it's 'pending'.
--   Errors: 'Booking not found' (not yours / missing); 'Only a pending request
--         can be withdrawn' (it was already accepted - use cancel_booking, which
--         hands the seat back and tells the driver).
--   Note: a pending request holds no seat and has no chat, so there is nothing to
--         return and no one to notify; the booking status trigger posts nothing
--         for 'withdrawn'. The app renders the "Withdrawn" line from the status.
--   Why security definer: students can't update bookings directly; this is the
--         only safe way to set the status.
create or replace function public.withdraw_request(p_booking_id uuid)
returns public.bookings
language plpgsql
security definer
set search_path = ''
as $$
declare
  b public.bookings;
begin
  select * into b from public.bookings where id = p_booking_id for update;
  if not found or b.user_id is distinct from auth.uid() then
    raise exception 'Booking not found' using errcode = '42501';
  end if;
  if b.status <> 'pending' then
    raise exception 'Only a pending request can be withdrawn';
  end if;

  update public.bookings set status = 'withdrawn' where id = b.id returning * into b;
  return b;
end;
$$;

-- Signed-in students only (logged-out visitors, the "anon" role, can't call it).
revoke execute on function public.withdraw_request(uuid) from public, anon;
grant execute on function public.withdraw_request(uuid) to authenticated;
```

### Indexes shaped like the feed's query

The feed asks for open rides that haven't left, soonest first, one page at a time. Both indexes hold only open rides, in exactly that order, with the ride's id as the tie-breaker for the page cursor, so a page is found by walking the index instead of sorting every ride.

```sql {linenos=inline,linenostart=28}
-- ---------------------------------------------------------------------------
-- Indexes for the hot path.
--   The feed query is: status = 'open' AND departure_time >= now()
--   [AND post_type = ?] ORDER BY departure_time, id, with a keyset cursor.
--   Both indexes are PARTIAL on status='open' so they hold only the rows the
--   feed can ever show (cancelled/full/completed excluded) - small and exactly
--   matched to the query. id is the cursor tie-breaker.
-- ---------------------------------------------------------------------------

-- Serves the All tab: future range + sort + keyset in one index-only scan.
create index if not exists rides_feed_open_idx
  on public.rides (departure_time, id)
  where status = 'open';

-- Serves the Offering / Looking tabs: post_type equality, then the same range.
create index if not exists rides_feed_open_type_idx
  on public.rides (post_type, departure_time, id)
  where status = 'open';
```

### Comments that explain the rules: `manage_riders`

Every one of my migrations opens by saying why it exists and what it changes, and 86 of our 90 functions have a comment right above them explaining what they do. This header lists the five ways a rider can leave a ride and what each one allows next.
```sql {linenos=inline,linenostart=1}
-- UniCab: drivers manage the riders on an upcoming ride (remove with a note),
-- and clear rules for who may request a ride again.
--
-- Why this migration exists
--   A driver could only cancel the WHOLE ride. Sometimes one rider has to come
--   off (they stopped answering, plans changed) while the ride goes ahead for
--   everyone else. That is a different event from cancelling:
--     * CANCEL - the ride is called off, or a rider backs out on their own.
--     * REMOVE - the driver takes ONE accepted rider off a ride that is still
--       happening, and must say why (a short note the rider sees in the chat).
--
--   A rider leaves a ride in one of five ways, and each is told apart:
--     withdrawn      - rider pulled a still-pending request     -> may request again
--     cancelled      - rider backed out after being accepted    -> may request again
--     declined       - driver said no to the request            -> blocked from that ride
--     removed        - driver took an accepted rider off        -> blocked from that ride
--     ride_cancelled - driver called off the whole ride         -> ride is gone
--   (ride_cancelled is stored as booking status 'cancelled' on a cancelled ride;
--   get_ride_riders() reports it separately.)
--
--   Changes:
--     1. bookings gains a 'removed' status and a removal_note column. The note
--        is required for 'removed', must contain real text (not only blanks),
--        and is at most 200 characters.
--     2. release_booking_seats() - private helper: hands an accepted booking's
--        seats back and reopens a full ride. cancel_booking() now uses it
--        (behaviour unchanged); remove_rider() uses it too.
--     3. remove_rider() - the driver's "Remove rider" action.
--     4. find_ride_chat() - private helper: the ride chat between a booker and
--        the ride's owner, if one exists. The booking status trigger now uses it
--        for both 'cancelled' and the new 'removed' line.
--     5. assert_can_request() - private helper holding the "can this person
--        request this ride?" rules, used by validate_booking() (new requests)
--        and request_booking() (requesting again). request_booking() reuses a
--        withdrawn/cancelled booking (one booking per rider per ride stays true)
--        and refuses the rest with a clear message.
--     6. get_ride_feed() - a ride you withdrew from or cancelled shows in your
--        feed again; declined/removed/active ones stay hidden.
--     7. get_ride_riders() - the driver's "Manage riders" list for one ride.
--
-- Rollback: rollbacks/20261029000001_manage_riders.rollback.sql
```

## Where the codebase falls short

There are several areas I would improve if given more time. First, the history of some database functions is difficult to follow because they have been rewritten across multiple migration files. For example, `get_ride_feed` has been modified in five migrations. To fix this, I would switch to Supabase’s declarative schemas, so that the current version of each function lives in one file and is easier to locate and maintain.

Second, the app sometimes identifies database errors by matching their text rather than using specific error codes. This means that changing an error message could unintentionally break how the front end handles it. If I had more time, I would introduce consistent error codes and update the front end and tests to rely on those codes instead. There is also some leftover code from my first version of round-trip booking that our app no longer uses; I would remove it to simplify our backend files.

Another major weakness is the deployment process. Database migrations are still applied manually on Supabase, and we don’t have a fully automated deployment process. I would introduce migration tracking, automated deployments through GitHub Actions, and a staging database where changes could be tested before reaching the team’s shared environment. Finally, our tests currently take around ten minutes to run, and some depend on real waiting periods or on the shared database’s state. I would move the test suite to a temporary database and use controlled time in the tests.

Since Claude Code drafted much of the SQL, I would place greater emphasis on documented peer reviews before merging. Only 4 of our 44 pull requests have written comments or reviews, so requiring an approval and using a review checklist covering permissions, `search_path`, grants, rollbacks, and tests would improve confidence in the codebase.

### One function, five versions, only one runs

```text
CodeBase/Supabase/migrations/20261004000001_ride_feed.sql
CodeBase/Supabase/migrations/20261014000001_requests_window.sql
CodeBase/Supabase/migrations/20261029000001_manage_riders.sql
CodeBase/Supabase/migrations/20261104000001_round_trip_legs.sql
CodeBase/Supabase/migrations/20261112000002_ride_search.sql
```
