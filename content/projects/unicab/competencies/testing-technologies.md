---
title: "Testing technologies"
subtitle: "Property-based testing with Hypothesis"
kind: "UniCab, CSC-324, Advanced, Verification"
contribution:
  - who: "Me"
    text: "I chose what to test and how (the ride-search helpers, search paging, and a state machine for booking), approved each step before it was built, and reviewed the results, including the two bugs Hypothesis found."
  - who: "Claude Code"
    kind: "ai"
    text: "Claude Code wrote the test code, the two testing modes and the GitHub Actions workflow to my plan, one step at a time."
  - who: "Teammates"
    text: "The tests reuse our team's shared test helpers (`tests/helpers.py`), which all three of us contributed to. Sheilla merged the pull request (#112)."
---

Unlike traditional tests, where you manually choose a few inputs and check the expected result, property-based testing focuses on defining rules that should hold for a wide range of inputs. That's what I developed for our application, using Hypothesis, a Python library for property-based testing. Hypothesis automatically generates hundreds of different inputs to try to break those rules. I used three of its main techniques: regular property tests (`@given`), a model-based state machine (`RuleBasedStateMachine`), and pinned examples (`@example`). I also configured two testing modes: a smaller development run with 20 examples per test, for faster local testing, and a larger CI run with 200 examples per test on GitHub Actions.

As I said before, I used Hypothesis to validate a few important parts of UniCab’s backend. First, I tested the distance calculation function, `distance_miles`, against mathematical properties: the distance should be the same in both directions, zero between identical locations, never more than half the Earth’s circumference, and nothing at all when any coordinate is missing. I also verified that the results matched an independent calculation and satisfied the triangle inequality. Second, I tested location parsing and the ride-matching algorithm, including whether searches correctly handle different capitalizations, incomplete location information, and distance limits. Third, I applied property-based testing to ride search and pagination. In those tests, I compared the database results against a separate Python model to verify that matching rides appear exactly once and in the correct order, pages are filled properly, return legs stay together with their corresponding outbound legs, and students never see their own rides. Finally, I built a state-machine test for the booking system. Hypothesis generates random sequences of actions, like posting rides, requesting seats, accepting or declining requests, withdrawing requests, and cancelling rides. After every action, the database is compared against the Python model to ensure all results stay consistent.

This approach was very effective, in my opinion, because it exposed problems that I probably would never have thought of when writing traditional tests. Hypothesis identified two real bugs. The first one occurs when a coordinate is an extremely small number (5e-324): the distance calculation fails with an underflow error, even though the database accepts that coordinate. The second one occurs when a ride is saved with an empty location name, such as “, Grinnell”. PostgreSQL treats an empty string as text contained in every string, which causes that ride to match searches for unrelated locations.

{{< visual "hypothesis-bugs" >}}

The scale of testing was another advantage. In the CI configuration, Hypothesis generated 3,200 test cases across 16 properties, alongside 200 booking sequences of up to 50 actions each. These sequences also tested many other important situations that could arise when users interact with our application, such as accepting requests, filling rides, cancelling rides with existing passengers, and requesting a ride again after withdrawing an earlier request. The database stayed consistent with the Python model throughout the tests. However, this approach has some limitations. Each generated test example makes real network requests, so running larger tests requires a separate temporary database. I also noticed that my initial state-machine design was not testing enough different random actions, because Hypothesis kept repeating certain steps (I caught that by tracking how often each action occurred). Finally, property-based testing cannot replace concurrency testing, because it doesn’t test what happens when two users perform an action at the same time.

{{< visual "property-tests-run" >}}

As demonstrated above, testing with Hypothesis is useful when the system has clear rules that have to be followed. In the future, I would use it for input validation and for date and time handling, and, if we were to introduce payment handling, for testing estimated ride contributions. I would also continue using pinned examples for regression testing. Whenever a bug is discovered, I can save the input that caused it so that future test runs can check that the same problem does not happen again.

## The code

### Properties of `distance_miles`

```python {linenos=inline,linenostart=40}
# Every latitude and longitude the rides table accepts (never NaN or infinity),
# down to the tiniest number a double can hold, 5e-324.
ANY_LATITUDES = st.floats(min_value=-90, max_value=90)
ANY_LONGITUDES = st.floats(min_value=-180, max_value=180)
ANY_POINTS = st.tuples(ANY_LATITUDES, ANY_LONGITUDES)
# Map positions as they really come from a phone: to 9 decimal places. Most
# tests use these; test_every_position_a_ride_accepts_has_a_distance tries the
# tiny numbers above, which distance_miles() can't handle yet.
LATITUDES = ANY_LATITUDES.map(to_9_places)
LONGITUDES = ANY_LONGITUDES.map(to_9_places)
POINTS = st.tuples(LATITUDES, LONGITUDES)
```

Each `@given` test states one rule that must hold for every position Hypothesis draws. `@example` adds a case that runs every time: here, two points on opposite sides of the Earth.

```python {linenos=inline,linenostart=169}
class DistanceProperties(SearchHelperProperties):
    """distance_miles(): the straight-line distance between two map positions."""

    @given(POINTS, POINTS)
    def test_distance_is_the_same_both_ways(self, a, b):
        """Going from a to b is exactly as far as going from b to a."""
        self.assertEqual(self.distance(a, b), self.distance(b, a))

    @given(POINTS)
    def test_a_place_is_zero_miles_from_itself(self, a):
        """Every place is exactly 0 miles from itself."""
        self.assertEqual(self.distance(a, a), 0)

    # Found by Hypothesis at full size: two places on opposite sides of the Earth
    # are exactly half way round, and the API's rounding pushed that past the
    # exact ceiling (see HALF_WAY_ROUND_MILES).
    @given(POINTS, POINTS)
    @example(a=(0.0, 0.0), b=(0.0, 180.0))
    def test_distance_is_between_zero_and_half_way_round_the_earth(self, a, b):
        """No distance is negative, and none is longer than half way round the
        Earth (12,436.9 miles): past that, going the other way is shorter."""
        miles = self.distance(a, b)
        self.assertGreaterEqual(miles, 0)
        self.assertLessEqual(miles, HALF_WAY_ROUND_MILES)

    @given(COORDINATES_WITH_ONE_MISSING)
    def test_a_missing_coordinate_gives_no_distance(self, coords):
        """With any coordinate missing, there is no distance (null), never a
        made-up one. Before distance_miles() was made strict, a missing
        coordinate came out as 12,436.9 miles."""
        lat1, lng1, lat2, lng2 = coords
        miles = self.call("distance_miles", p_lat1=lat1, p_lng1=lng1, p_lat2=lat2, p_lng2=lng2)
        self.assertIsNone(miles)

    @given(POINTS, POINTS)
    def test_distance_agrees_with_a_second_formula(self, a, b):
        """The database's haversine formula agrees with Vincenty's formula,
        worked out in Python, to within 0.01 miles (about 50 feet)."""
        self.assertAlmostEqual(self.distance(a, b), great_circle_miles(*a, *b),
                               delta=ROUNDING_MILES)

    @given(POINTS, POINTS, POINTS)
    def test_a_stop_on_the_way_never_makes_a_trip_shorter(self, a, b, c):
        """The triangle inequality: a to c directly is never longer than a to b
        and then b to c (allowing 0.01 miles for rounding)."""
        direct = self.distance(a, c)
        via_b = self.distance(a, b) + self.distance(b, c)
        self.assertLessEqual(direct, via_b + ROUNDING_MILES)
```

### Pinned examples for the two bugs

Each bug's failing input is pinned with `@example`, so every run tries it first, and the test is marked as an expected failure. With `strict=True`, a fixed bug turns the test's pass into a reported failure, so the marker comes off and the test stays on as an ordinary regression test.

```python {linenos=inline,linenostart=218}
    # Found by Hypothesis: a position as tiny as 5e-324 makes the call fail.
    @pytest.mark.xfail(strict=True, reason="Postgres stops with 'value out of range: underflow' "
                                           "when a coordinate is tiny, e.g. 5e-324")
    @given(ANY_POINTS, ANY_POINTS)
    @example(a=(5e-324, 0.0), b=(0.0, 0.0))
    def test_every_position_a_ride_accepts_has_a_distance(self, a, b):
        """The rides table accepts any latitude from -90 to 90 and longitude
        from -180 to 180, so every two of them should have a distance.

        Not today: Postgres stops with an error, instead of rounding to 0, when
        a step of the formula gives a number too small for a double. radians()
        of 5e-324 is one, so the call is refused ("value out of range:
        underflow"). A phone never sends such a number, but a student could
        save one on a ride through the API.
        """
        self.distance(a, b)
```

```python {linenos=inline,linenostart=294}
    # Found by Hypothesis: a ride to ", Grinnell" (no place name) matches every search.
    @pytest.mark.xfail(strict=True, reason="An empty place name matches every search: "
                                           "in Postgres, strpos(name, '') is 1")
    @given(st.text(st.sampled_from("abc"), max_size=10),
           st.text(st.sampled_from("xyz"), min_size=1, max_size=10))
    @example(ride_place="", searched_place="x")
    def test_places_with_nothing_in_common_do_not_match(self, ride_place, searched_place):
        """With no map positions, a ride to one place doesn't match a search
        for a different place in the same city. The two names here share no
        letters, so neither one contains the other.

        Not today: when the ride's place has no name (it was saved as
        ", Grinnell"), it matches a search for any place at all. ride_goes_to()
        asks whether one name contains the other, and in Postgres every text
        contains the empty one: strpos('x', '') is 1.
        """
        self.assertFalse(self.goes_to(f"{ride_place}, Grinnell", NO_POSITION,
                                      searched_place, "Grinnell", NO_POSITION))
```

### The booking state machine

The machine's rules are what students do. At each step Hypothesis picks a rule and its arguments: `@precondition` keeps a rule to the states where it applies, the `rides` Bundle hands the rides the driver posts to later rules, and `event()` counts how often each situation came up (the Events in the run above).

```python {linenos=inline,linenostart=227}
class BookingMachine(RuleBasedStateMachine):
    """Random sequences of booking actions, checked against BookingModel after every step."""

    rides = Bundle("rides")
```

```python {linenos=inline,linenostart=359}
    @initialize(target=rides, seats=SEATS_OFFERED)
    def post_first_ride(self, seats):
        """Every example starts with one ride posted, so the riders have
        something to ask for from the first step."""
        return self.post_ride(seats)

    @rule(target=rides, seats=SEATS_OFFERED)
    def post_ride(self, seats):
        """The driver posts a one-way ride offering ``seats`` seats."""
        resp = self.driver.insert("rides", helpers.ride_row(
            origin="Property test start", destination="Property test stop", seats=seats))
        assert resp.ok, f"Could not post a ride: {resp}"
        ride_id = resp.data[0]["id"]
        self.model.post_ride(ride_id, seats)
        self.read_database()
        return ride_id

    @rule(ride=rides, rider=RIDERS, seats=SEATS_WANTED)
    def rider_asks_for_seats(self, ride, rider, seats):
        """A rider asks for seats on a ride: for the first time, again after
        leaving, or when the rules say no."""
        old_booking = self.model.booking_of.get((ride, rider))
        refusal = self.model.request_refusal(ride, rider, seats)
        if refusal == "Not enough seats left":
            event("a request asked for more seats than were left")
        if refusal and ("declined" in refusal or "removed" in refusal):
            event("a declined or removed rider asked again")
        resp = self.act(self.riders[rider], "request_booking",
                        {"p_ride_id": ride, "p_seats": seats}, refusal)
        if refusal is None:
            if old_booking:
                event("a rider who had left asked again")
                assert resp.data == old_booking, "Asking again should reuse the rider's booking"
            self.model.request(resp.data, ride, rider, seats)

    @precondition(lambda self: self.bookings_that_are("pending"))
    @rule(data=st.data())
    def driver_accepts_a_request(self, data):
        """The driver accepts one of the pending requests."""
        self.respond(self.pick(data, self.bookings_that_are("pending"), "request"), accept=True)
```

After every step, each `@invariant` runs. This one compares every ride and booking in the database, read with the service key so nothing is hidden, with the Python model.

```python {linenos=inline,linenostart=519}
    @invariant()
    def the_database_matches_the_model(self):
        """Every ride and booking is exactly as the model says: each ride's seats
        taken and status, and each booking's rider, seats and status."""
        for ride_id, ride in self.model.rides.items():
            row = self.database[ride_id]
            assert (row["seats_filled"], row["status"]) == (ride.filled, ride.status), (
                f"{ride.name}: the database has {row['seats_filled']} seats taken and "
                f"'{row['status']}', the model {ride.filled} and '{ride.status}'")
            in_database = {b["id"]: (b["user_id"], b["seats"], b["status"])
                           for b in row["bookings"]}
            in_model = {booking_id: (self.riders[b.rider].id, b.seats, b.status)
                        for booking_id, b in self.model.bookings.items() if b.ride_id == ride_id}
            assert in_database == in_model, (
                f"{ride.name}'s bookings: the database has {in_database}, the model {in_model}")
```

### Two testing modes

pytest loads `conftest.py` before any test, and it sets up both modes; `--hypothesis-profile=ci` picks the full-size one on GitHub Actions. Neither has a time limit per example, since every example calls the database over the network.

```python {linenos=inline,linenostart=41}
# Each example calls the database over HTTP, so Hypothesis's usual limit of
# 200 ms per example (the deadline) would fail tests for being slow rather than
# wrong. Both profiles turn it off.
settings.register_profile("dev", max_examples=20, stateful_step_count=20, deadline=None)
settings.register_profile("ci", max_examples=200, deadline=None, print_blob=True)
settings.load_profile(os.environ.get("HYPOTHESIS_PROFILE", "dev"))
```
