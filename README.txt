INDRAPROJECTS Task Manager v7.13 (prototype)

New in v7.13
- The logo in the top bar has the spinning circle around it again, like the login logo.
- Login page with three demo logins (Admin, Team Lead, Staff) is unchanged.

New in v7.12
- The login page is back. Demo logins for Admin, Team Lead and Staff are on it. Tap a demo login to go straight in. You can also type a username and password.
- The logo is in the top bar.
- Log out is in the left menu. It returns to the login page.
- Switching between Admin, Team Lead and Staff from the menu still needs no password.

New in v7.11
- The left menu (Dashboard, Projects, Tasks, Assign, Updates, Team, Meet Call, Attendance, Leave, Notifications, Settings) is hidden behind a Menu button at the top left.
- Tap Menu to slide it in. It closes after you choose a page, when you tap outside it, or with the Close menu button.
- The page content now uses the full width.

New in v7.10
- Dashboard: each project and task is a short row. Tap the ⋯ button to open a side panel with its options. Tap the name to open its details.
- Projects page: each row shows only the project name. Tap it to see the details.
- Staff and Team Lead see the same short rows and ⋯ options. The options show the actions that apply to that item.

New in v7.9
- The login screen is removed. The app opens straight in.
- No password is asked for Admin, Team Lead or Staff. Use the "Enter as" buttons in the left menu to switch between them, or pick a person from the list under the buttons.
- The Log out button is removed.

New in v7.8
- Login works even when the browser blocks local storage (some private windows, previews and embedded viewers). If storage is blocked, the data lasts only until the page is closed or reloaded.
- If a login problem happens, the reason now appears under the login form instead of nothing happening.

New in v7.7
- Every account has a username. Admin: admin. Team leads: teamlead1 and teamlead2. Staff: their name in small letters with no spaces (for example, ashademo).
- Log in with the username, phone number or full name, plus the password.
- The demo logins panel now shows each username. Clicking a row fills in the username and password for you.

New in v7.6
- Log in with your phone number or full name, plus your password. You go straight in.
- The OTP step after the password is off. To turn it back on, set OTP_AFTER_PASSWORD to true in the script.
- Forgot password still sends an OTP to your phone.

New in v7.5
- Login: you no longer need to pick the right Admin, Team Lead or Staff tab. The role comes from the phone number. Enter phone and password, press Log in, then enter the OTP.
- If the saved data in your browser is damaged, the app starts again with the demo data instead of showing a blank login page.
- The WhatsApp contact on the login page is now a round logo button. It opens WhatsApp only when tapped.

New in v7.4
- Login: enter phone and password, then press Log in. An OTP is sent to that phone; enter it and press Verify to go inside. The separate Send OTP button is removed. Forgot password still uses OTP.
- Login background: the big logo sits in the centre behind the login card and turns slowly clockwise in place.
- Theme: new light blue colour theme on every page. The dark option is removed from the background colours. Saved settings from older versions move to the new theme once.

New in v7.3
- Projects page: every project is one compact numbered row (number, name, team or individual, lead, members, progress bar and %). Nothing else shows until you tap a row.
- Tapping a project opens its details with the project period: From and To dates, total days, and days left or overdue. Lead, members and team progress are still shown there.
- Progress percentage is shown on every project row for all roles. Admin and Team Lead also see the average progress and the total task count in the summary at the top.
- New animated background: drifting cream and tan gradient, moving grid, light sweep, floating particles that react to the pointer, faint rotating logo and grain texture. Motion is switched off for people who prefer reduced motion.
- Dashboard, tasks, assign, updates and the other pages are unchanged.

Open index.html in any modern browser. Demo logins are listed under the sign-in form.

New in v7.2
- Submissions: every In progress project now has the Submissions box (GitHub repository link + ZIP only) for Admin, Team Lead and Staff. Upcoming and completed projects do not.
- Admin can create a new Team Lead (Team tab > Add new team lead: name, phone, password). Then assign staff to that lead from "Unassigned staff".
- Given date decides the list: a project or task with a future given date goes to Upcoming and moves to In progress / New on its own when that day comes. Tasks have an "Upcoming tasks" box on the Tasks page. Upcoming tasks cannot be started early.
- Phone fix: cards were cut off on the right on small screens (page was wider than the phone). Fixed. Wide tables scroll inside their card.

New in v7.1
- The left menu now scrolls on its own. The page scrolls separately.
- Open a current (in progress) project: a Submissions section shows a GitHub repository link box and an upload box that accepts ZIP files only (up to 2 MB, checked by name and content). Team lead and admin see the submissions with Download ZIP.

New in v7
- Theme: new soft cream / beige / tan / charcoal colour theme (from the UI/UX poster) on every page. Layout, spacing and mobile/laptop sizing are unchanged. A few gentle animations were added (page fade-in, dialog pop-in, button press, upload box hover).
- Submit: when staff or a team lead presses Submit, a box asks for the GitHub repository link and a ZIP file (.zip, up to 2 MB). Both are required. The team lead and admin see the link, a Download ZIP button and an Open repository button on the task and update details. Larger files should stay in the GitHub repository.
- Old saved dark background setting is switched to the new cream theme automatically.

New in v6
- Attendance: the date box now accepts a full 4-digit year (2020-2099). Before, the page redrew itself after the first digit and the year could not be typed. All date boxes in the app also stop at 4-digit years.
- Meet Call (new tab for Admin, Team Lead and Staff):
  - Admin can call all team leads. A team lead can call only their own team. Staff cannot start a call. Nobody can call one person alone.
  - Paste your Google Meet link once (use "Create a Meet link" to make one). It is saved, so the next call is one tap on "Call now". The Meet link opens for the caller.
  - Everyone being called gets a full-screen ringing alert (ringtone, vibration, title flash, and a system notification if allowed) with Join and Decline.
  - A small "History" list sits under the call box, only on the Meet Call page. Admin sees all calls, a team lead sees their own and received calls, staff see calls they received (Joined / Declined / Missed).
  - The old video-room "Meeting" box in Team was removed.
- Leave: staff -> team lead -> admin, then the team lead grants it. The team lead can now also reject. End date cannot be before start date.
- Tasks: admin and team leads can both assign tasks. Every task has a Given date and a Deadline (deadline cannot be before the given date). Both show on the task card.

Before going live
- Calls and alerts reach other people only if they use the same browser here, because data is stored in each browser. For real phone-to-phone ringing connect a shared database (for example Supabase) and add push notifications.
- OTP: set SMS_ENDPOINT in the script to send OTP codes by SMS or WhatsApp.
- ZIP files are kept in the browser (localStorage) in this prototype. With a shared database or file storage (for example Supabase Storage) they can be shared between devices.
- Passwords are stored as plain text here. Hash them on a server before real use.
