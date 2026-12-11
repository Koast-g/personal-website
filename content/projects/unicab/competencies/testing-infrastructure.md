---
title: "Testing infrastructure"
kind: "UniCab, CSC-324, Basic, Verification"
artifact: "search-test-failure"
---

My testing infrastructure uses pytest and GitHub Actions to make the testing process easy to run, both locally and automatically. On my machine, to run all the tests, I can type a single command: `python3 -m pytest tests -q`. The shared test helpers create test student accounts, sign them in using the same process as the app, and delete them after testing. My local keys are stored in a `.env` file. I also set up two GitHub Actions workflows. The first one runs the backend tests against our team’s Supabase project, and the second one starts a temporary Supabase instance using the Supabase CLI and measures code coverage with plpgsql_check. Both of these workflows are triggered automatically whenever a backend change is pushed or proposed in a pull request. There is also a manual option, available with the click of a button. The results of these tests appear directly on the pull request, which allows us to catch issues before merging into the main branch.

This infrastructure saved me work when I was developing the ride search feature (PR #95). Before opening the pull request, I ran the test suite, and one of the 14 search tests failed. A ride with a manually entered location but no map coordinates was assigned a distance of 12,437 miles instead of having no distance at all. The failed test led me to the part of the code responsible for calculating distance, where I was able to easily identify and fix the error.
