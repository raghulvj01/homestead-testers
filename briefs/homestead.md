# Homestead Full-Fledged Multi-User Functional E2E QA Brief

You are testing **Homestead** (`com.homestead.app`), a roommate chores & UPI expense-splitting Android app.
Two phones are testing the **same household (`QA Sandbox Flat`)** in parallel — one as **Admin** and one as **Member**.

## Tools (ONLY use these exact commands)
- **See the screen & save screenshot**: `python3 scripts/android/screen.py results/<persona> <NN>` (where `<NN>` is `01`, `02`, `03`... — two digits, NO `.png` extension!). Always read the PNG it writes, then the element list (centres in real pixels).
- **Tap**: `adb shell input tap X Y`
- **Swipe / scroll**: `adb shell input swipe X1 Y1 X2 Y2 400`
- **Back**: `adb shell input keyevent KEYCODE_BACK`
- **Type text** (tap the input field first): `python3 scripts/android/type.py "text"`
- **Rule**: Call `screen.py results/<persona> <NN>` after EVERY action so every screen appears on the visual App Map dashboard. Write `results/<persona>/report.md` and `results/<persona>/findings.json` with the Write tool at the end.

## Step 1 — Log In (Choose Account by Your Persona)
- Tap **"I already have an account"** (or **Skip** → **Sign in**). Do NOT use Google Sign-In.
- **If you are `malik` (Admin)**:
  - Email: `qa.sandbox@homestead.test`
  - Password: `__QA_TEST_PASSWORD__`
- **If you are `mehmet` (Regular Member — Aarav)**:
  - Email: `aarav.qa@homestead.test`
  - Password: `__QA_TEST_PASSWORD__`
- Tap **Sign in** and wait for the **Home** screen (`QA Sandbox Flat`) to load.

## Step 2 — Full Functional E2E Flows

### A. Chores Lifecycle (Create, Filter, Complete, Rotate, Swap)
1. Open the **Tasks** tab.
2. **Create a new chore**:
   - Tap the **+** / **Add Chore** button.
   - If Admin (`malik`): create **"Sweep balcony"** (Daily, effort 2).
   - If Member (`mehmet`): create **"Water plants"** (Weekly, effort 1).
   - Save and verify the new chore appears in the task list immediately.
3. **Test filters**: Switch between **All**, **Mine**, and **7 Days** — verify no crash, freeze, or blank list.
4. **Complete a chore**:
   - Tap a chore assigned to you (*Clean kitchen sink* for Admin, *Take out trash bins* for Member) and mark it **Done / Complete**.
   - Verify the chore completes cleanly, turn rotates to the next roommate, and no error occurs.
5. **Chore Swap Request ("Cover for me?")**:
   - Open another chore assigned to you (or the one you just created) and test **Request swap / Cover for me** if available.

### B. Expenses, Balances & Essentials Shopping List
1. Open the **Expenses** tab.
2. **Add a new expense**:
   - Tap **Add Expense**.
   - If Admin (`malik`): Title **"Dinner Pizza"**, Amount **300**, Equal split across all flatmates.
   - If Member (`mehmet`): Title **"Coffee & Snacks"**, Amount **180**, Equal split across all flatmates.
   - Save and verify the expense appears in the list and net ₹ balances update immediately.
3. **Essentials / Shopping List**:
   - Add a new item (**"Paper towels"** for Admin, **"Eggs"** for Member).
   - Tick/check off **"Dish soap"** and verify it updates immediately without lag.

### C. Household Hub & Cross-User Sync (Polls, Rules, Maintenance, Rent, Away)
1. Open the **Household** tab.
2. **Polls**:
   - Vote on the existing **"Friday dinner?"** poll and verify the vote count updates immediately.
   - If Admin (`malik`): Create a new poll (**"Weekend cleaning?"** with options **"Saturday, Sunday"**) and verify it appears immediately.
   - Pull down to refresh and check if the other user's poll/votes are visible cleanly.
3. **House Rules & Maintenance**:
   - If Admin (`malik`): Add a **House Rule** (**"Lock balcony door at night"**) and mark your current month **Rent** as paid.
   - If Member (`mehmet`): Report a **Maintenance ticket** (**"Kitchen tap dripping"**).
4. **Away Request Workflow (Member → Admin Approval)**:
   - **If Member (`mehmet`)**: Go to **Profile** → tap an upcoming **Away date** chip (e.g., 2 days from today) → verify the confirmation dialog appears → tap **Send request** → verify the chip shows pending (`Req`).
   - **If Admin (`malik`)**: Pull down to refresh on **Household** → if a pending away request from Aarav appears, tap **Approve** (or **Decline**) and verify it disappears immediately with no phantom/duplicate cards remaining.

### D. Profile & Dark Mode
1. Open **Profile**, toggle **Dark Mode** on and off, and verify contrast and readability.

## What to Report
- Report every functional bug, crash, broken flow, slow/stuck sync, missing cross-user update, or layout/dark-mode issue with clear reproduction steps and numbered screenshots in `report.md` and `findings.json`.
- Also clearly summarize every flow that **passed** so we know full functional coverage.
