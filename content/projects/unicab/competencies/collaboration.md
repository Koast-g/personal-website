---
title: "Collaboration"
kind: "UniCab, CSC-324, Basic, Engineering"
artifact: "round-trip-thread"
---

One example of collaboration in fixing bugs was addressing leftover test accounts in our shared Supabase database. Nicole pointed out 207 such accounts, with 166 open rides filling the rider feed, and assigned this issue to me (PR #90). I addressed this bug in my PR #91 by adding a cleanup step that removes leftover test accounts older than one hour before each backend test run (it never deletes real rider or driver accounts). Since we all use the same database, the one-hour limit was needed so that the cleanup wouldn’t interfere with my partners’ tests. Another collaboration example was when I worked on round-trip booking. On GitHub, I opened issue #59 to discuss how we should handle booking just one leg of a round trip. After discussing the design with Nicole (tracking availability for each leg separately), I implemented it in PR #84. After that PR was merged, Nicole’s PR #86 replaced my per-leg design with two linked one-way rides, which I then reviewed and merged.

I also reviewed Sheilla’s messaging tests in PR #54. While reviewing these tests, I identified that users were able to send empty messages (issue #60). Lastly, Sheilla and I worked extensively on profile setup and the Profile page (PR #101 and PR #108). My main responsibility in that collaboration was implementing the backend (name validation, ride counts, and account deletion) and preparing a plan for the front-end implementation. We also discussed in person which profile information should be editable (profile photo, name, bio) and which should remain permanent (email, class year, date of birth). Sheilla then used my plan to build the front end.

Overall, our collaboration was smooth: we were able to overcome most obstacles by communicating either in person or over messaging platforms. At the beginning of the semester, however, communication was a challenge. When we signed our team contract, I believe we set a somewhat unrealistic expectation for response time (4 hours). After I brought this issue up with the group, we went back to our contract and adjusted it accordingly.
