---
title: "Self-learning"
kind: "UniCab, CSC-324, Basic, Engineering"
---

At the beginning of the semester, our team developed a Tech Talk covering Swift, Xcode, and SwiftUI. Our original plan was to use SwiftUI for the frontend, Vapor (server-side Swift) for the backend, and Swift Testing for automated tests. However, our backend architecture changed considerably over the next few weeks. Nicole initially started building a Node.js server, but Sheilla introduced Supabase, which provided us with a hosted PostgreSQL database, authentication, and an automatic API. As a result, the backend no longer required us to write a traditional server in Swift. Instead, most of my work involved writing SQL migrations, database functions, and access rules. Our testing strategy also took a different turn: our backend tests were written in Python using pytest. Therefore, the original Tech Talk became less relevant to my responsibilities.

For the rest of the semester, I spent my time studying the SQL migrations that Claude Code helped me write and understanding how each part of the database worked. I read each migration from the beginning, starting with its explanation of why the change was needed, then reviewing the comments describing what each function did, who could access it, and why it needed additional permissions, before moving on to the SQL itself. I also used Claude Code to explain concepts I did not initially understand, such as Row-Level Security and `SECURITY DEFINER`.
