---
title: "Infrastructure"
kind: "UniCab, CSC-324, Basic, Engineering"
artifact: "clock-skew"
---

Throughout the development of the backend, I used VS Code and Claude Code. Claude Code drafted most of the SQL, tests, and GitHub Actions workflows based on my plans and ideas, and I personally reviewed, sometimes modified, and tested these drafts. I used Git and GitHub to manage my work on a separate `supabase-backend` branch, create pull requests, and collaborate with my project partners through code reviews. For database development, I used Supabase. Each of my database changes is stored in our repository as a numbered migration file with a matching rollback file (a way to reverse the change to the database). However, I still have to apply changes to our database manually, through psql or Supabase’s SQL Editor. GitHub Actions and the Supabase CLI automatically build a new database from all the migration files whenever a pull request changes the backend. This checks that the backend can be rebuilt successfully using only the files in our repository.

{{< visual "dev-pipeline" >}}

While working on the backend, I ran into a problem with one of the tests for the feed portion of our app. The test creates a ride scheduled two seconds in the future, waits, and then checks whether the ride disappears from the feed. However, the database rejected the ride with the error “Departure time must be in the future.” The problem was that the database runs on Supabase’s servers, and its clock was 2.47 seconds ahead of my laptop’s. This meant that a ride scheduled two seconds ahead on my computer was already in the past for the database. Our setup both caused the problem and helped me solve it. Because the database runs on a different machine than my tests, the two clocks were not in sync, so the test failed, making it look like a bug in my code. The pytest output showed me exactly which test failed and provided the database’s error message. I then used psql to compare the two clocks with a simple query and figure out what was going on. I fixed it by giving the test a 10-second margin and a 13-second wait.
