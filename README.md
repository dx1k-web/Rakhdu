# Rakhdu

Rakhdu is a mobile-friendly trip expense splitter. Create a trip, add
the people travelling with you, record shared expenses, and see who owes
whom.

The app is a single-page HTML application. It uses Supabase for shared
trips and live updates, allowing members to open the same trip on
different devices with an invite code.

## Features

-   Create a trip with a name, currency, members, and an optional
    budget.
-   Join a shared trip using its invite code and your display name.
-   Record expenses with a description, date, category, payer(s), and
    people sharing the cost.
-   Split costs equally or enter custom shares and multiple payer
    contributions.
-   Review balances to see who paid, who owes, and how much.
-   Settle up by recording payments between members.
-   Track spending by category and compare it with the trip budget.
-   View trip activity showing the member name, action, and time of
    recent changes.
-   Export and import a backup of trip data, or copy a shareable trip
    summary.
-   Use multiple currencies, including INR, USD, EUR, GBP, JPY, AED, and
    more.

## Project architecture

-   **Front end:** HTML, CSS, and vanilla JavaScript in `Rakhdu.html`.
-   **Database and authentication:** Supabase.
-   **Live updates:** Supabase Realtime subscriptions on trip and
    activity-log tables.
-   **UI libraries:** Supabase JavaScript client, GSAP, and Lenis.
    Google Fonts are loaded remotely.

## Supabase setup

The current front end is configured with a Supabase project URL and a
publishable browser key. A publishable key is intended for browser use;
database security must be enforced through Row Level Security (RLS) and
database functions.

Before shared-trip features will work:

1.  Open the Supabase project configured in `Rakhdu.html`.
2.  In Supabase Authentication settings, enable **Anonymous Sign-Ins**.
3.  Run the Rakhdu database setup SQL in **SQL Editor**. The setup must
    create the `trips`, `trip_members`, and `activity_logs` tables;
    configure the required RLS policies and Realtime publication; and
    create these RPC functions:
    -   `create_trip`
    -   `join_trip`
    -   `update_trip_data`
    -   `delete_trip`
    -   `my_trips`
4.  Confirm the SQL runs successfully before testing the app.

**Important:** The database setup SQL is not included in this README.
Running or deploying the HTML file does not create the Supabase database
objects. Keep the setup SQL alongside the project so the backend can be
recreated.

## Run locally

Rakhdu is a static web app and has no build step or package
installation.

1.  Download or clone this repository.
2.  Open `Rakhdu.html` in a modern browser, or serve the repository with
    any simple static web server.
3.  Complete the Supabase setup above to use shared trips.

## Deploy with GitHub Pages

1.  Open the repository's **Settings → Pages**.
2.  Under **Build and deployment**, choose **Deploy from a branch**.
3.  Select the `main` branch and the root folder, then save.
4.  Wait for GitHub Pages to publish the site.
5.  Open the published URL and test creating a trip and joining it from
    a second device.

To make the app open at the root URL, rename `Rakhdu.html` to
`index.html`, or configure the hosting provider to serve `Rakhdu.html`
as the entry page.

## Using a shared trip

1.  On the first device, open Rakhdu and choose **New trip**.
2.  Enter the trip name, currency, and at least two member names.
3.  Create the trip and share its eight-character invite code.
4.  On each other device, choose **Join with trip code**, enter the code
    and the member's display name, then join.
5.  Add expenses, edit trip details, and record settlements. Other
    connected members should receive trip changes through Supabase
    Realtime.

If a member name has already been claimed in that trip, choose a
different display name.

## Data and synchronization notes

-   Trip data is also cached in browser local storage under the key
    `rakhdu_v1`.
-   Cloud initialization loads trips associated with the current
    anonymous sign-in. Trips that exist only in another browser's local
    storage are **not automatically migrated** to Supabase.
-   Anonymous sign-in identifies a browser session, not a verified
    real-world person. Keep the same browser storage if you want to
    retain that device's anonymous identity.
-   Concurrent edits are saved as whole-trip data updates. If two people
    edit at nearly the same time, the later save can overwrite an
    earlier change.
-   Activity entries use the member name associated with the anonymous
    session. They are useful as a trip history, but they are not
    verified identity records.
-   The app loads up to the latest 40 activity entries for the selected
    trip.

## Security notes

-   Never put a Supabase **service-role key** or any other secret key in
    the HTML file.
-   Keep RLS enabled and review the policies and security-definer RPC
    functions before making the project public.
-   Anyone with a valid invite code may attempt to join that trip. Share
    codes only with the intended group.
-   A display name is not authentication or proof of identity.

## Repository files

-   `Rakhdu.html` --- the application.
-   `README.md` --- project overview and setup instructions.
