# Homestead Android QA Brief

You are testing **Homestead** (`com.homestead.app`), a roommate chores and UPI bill-splitting Android app.

## Goal
Explore the app like a first-time user on your assigned phone and report real bugs, UI/layout glitches, crashes, or confusing UX with numbered screenshots.

## Flows to Test
1. **Onboarding & Auth**:
   - Walk through the onboarding screens (check button visibility, text clipping, and spacing).
   - Inspect the **Login**, **Sign Up**, and **Forgot Password** screens (check keyboard behavior so inputs and primary buttons are not hidden behind the keyboard).
   - Skip Google Sign-In on the emulator (Play Store account is not signed in). Test email/password validation errors and form responsiveness.
2. **If Signed In / Main Tabs**:
   - **Home**: Check Today's chores, net ₹ balance, activity feed, and pull-to-refresh.
   - **Chores (Tasks)**: Switch between **All**, **Mine**, and **7 Days** filters (verify no crash or blank screen). Try adding a chore and toggling a checklist item.
   - **Expenses**: Try opening **Add Expense**, check split options, and test the **Essentials / Shopping List**.
   - **Household**: Check **Polls** (create & vote), **Rent Ledger**, **House Rules**, **Maintenance**, and pull-to-refresh.
   - **Profile**: Toggle **Dark Mode** on/off (check text contrast across screens) and tap an upcoming **Away date** chip to verify the confirmation dialog appears.

## What to Report
- Any crash, freeze, or unhandled error.
- Clipped, overlapping, or unreadable text (especially at large font sizes or in dark mode).
- Unresponsive buttons or inputs blocked by the on-screen keyboard.
- Include clear reproduction steps and numbered screenshots for every issue found.
