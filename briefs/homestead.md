# Homestead Android Logged-In QA Brief

You are testing **Homestead** (`com.homestead.app`), a roommate chores and UPI bill-splitting Android app.

## Step 1 — Log In to the Dedicated QA Sandbox Account
- On the Onboarding screen, tap **"I already have an account"** (or tap **Skip** → **Sign in**).
- Sign in using Email & Password (do NOT use Google Sign-In on the emulator):
  - **Email**: `qa.sandbox@homestead.test`
  - **Password**: `__QA_TEST_PASSWORD__`
- Tap **Sign in** and wait for the **Home** screen (`QA Sandbox Flat`) to load.

## Step 2 — Test All 5 Logged-In Tabs
1. **Home Tab**:
   - Inspect today's chores, net ₹ balance, and activity feed.
   - Pull down to refresh and verify data stays clean.
   - Tap a chore card (e.g., *Clean kitchen sink*) to open its detail modal and inspect layout/buttons.
2. **Chores / Tasks Tab**:
   - Tap the **Tasks** tab in the bottom bar.
   - Switch across **All**, **Mine**, and **7 Days** filters — verify there is **no crash, freeze, or blank screen**.
   - Inspect the task list and rotation order.
3. **Expenses Tab**:
   - Tap the **Expenses** tab in the bottom bar.
   - Inspect balances, recent expenses (*Milk and Bread*, *Wi-Fi Bill*), and **Essentials / Shopping List** (*Dish soap*).
   - Tick/toggle *Dish soap* and verify it updates immediately.
   - Open **Add Expense** modal, verify inputs and keyboard behavior, then close it.
4. **Household Tab**:
   - Tap the **Household** tab in the bottom bar.
   - Inspect members, **Polls** (*Friday dinner?*), **Rent Ledger** (₹24,000), **House Rules**, and **Maintenance**.
   - Vote on an option in *Friday dinner?* and verify the vote count updates immediately.
   - Pull down to refresh and verify polls remain visible and no fake/phantom away requests appear.
5. **Profile Tab**:
   - Tap the **Profile** tab in the bottom bar.
   - Toggle **Dark Mode** on and off and check text readability and contrast.
   - Tap an upcoming **Away date** chip and verify the confirmation dialog appears (tap **Cancel** so you don't spam requests).

## What to Report
- Any crash, freeze, blank screen, or unhandled error.
- Clipped, overlapping, or unreadable text (especially at 1.3× font scale or in Dark Mode).
- Unresponsive buttons, slow/stuck updates, or keyboard covering inputs/save buttons.
- Write your final report to `report.md` and `findings.json` with numbered screenshots for every issue found.
