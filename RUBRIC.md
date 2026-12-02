# RUBRIC.md: how your spec is reviewed

Akshay uses this page to review your SPEC.md. You use the same page to check your own spec first. No surprises.

The review arrives as a GitHub issue on your repo. Its title is one of these:

- **Spec review: GO** means start building. You may also get some suggestions. Suggestions do not stop you.
- **Spec review: FIX FIRST** means change something first, then send the spec again.

## Part A: Blockers (these mean FIX FIRST)

Your spec gets FIX FIRST only for these 4 things. Each one would break the build today.

1. **The app needs something we cannot build today.**
   It needs a login, a server, sharing data between users, or an API key.
   Alerts or alarms while the app is closed also need a server.
   Fix: make a version for one person on one phone. It can show what is due when the person opens it.
2. **The app has more than 3 features.**
   Fix: keep the 3 most important. Move the rest to "Later".
3. **Fewer than 3 checks, or a check that nobody can test.**
   A stranger must be able to do each check and say pass or fail.
   "The app is easy to use" is not a check. "See: Maths shows 73%" is a check.
4. **No "Not doing" section.**
   Fix: write at least 3 things the app will not do.

## Part B: Suggestions (you still get GO)

These make a spec sharper. They do not stop you from building.

1. **Person:** one real person, not a group. "Priya, a hostel first-year" is better than "students".
2. **Pain:** it says how often the problem happens. Weekly or more is best.
3. **Story of use:** it goes step by step. It talks about actions and results, not screens.
4. **What the app remembers:** it uses real sample data, like your real subjects or real expenses.
5. **Checks:** every check starts from an empty app. At least one check is an edge case.
6. **Edge cases:** empty input, zero, wrong input and too many items are covered.
7. **Not doing:** at least 3 items. **Later:** your extra ideas wait here.
8. **Look and feel:** 3 words.
9. **No `[TO DECIDE]` left** in the spec.

## Part C: What a review looks like

Every review has:

1. The verdict: GO or FIX FIRST.
2. One thing you did well.
3. At most 3 questions to make the spec sharper.

## Check your own spec (self-check)

Before you push "SPEC ready for review", answer these with yes or no:

1. Does the app work for one person, on one phone, with no login and no server?
2. Does it have 3 features or fewer?
3. Does it have at least 3 checks, each with Start, Do and See?
4. Can a stranger do each check and say pass or fail?
5. Is there a "Not doing" list?

Five yeses means your spec is ready.
