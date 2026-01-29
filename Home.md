# OctoStore proposed flow

1. [developer] includes ms-store-publish.json in repo
2. [developer] can login to ms-octo.store to see status of their submission
3. [OctoStore] scans GH for ms-store-publish.json
4. [OctoStore] finds ms-store-publish.json -> creates record in DB
5. [OctoStore] validates ms-store-publish.json -> updates record in DB
6. [OctoStore] sends email to admin to reserve app name in our Partner Center account
7. [OctoStore admin][manual] Reserve app name in Partner Center, updates record in DB.
8. [OctoStore] creates a new link-only app submission for the app, updates record in DB.
9. [OctoStore] periodically scans app submission for updates from Partner Center team, updates record in DB.
10. [OctoStore] app is approved. Send email to ISV: "[Preview] your app in the Store. When you're ready, [create an account] to claim your app."
11. Problem: OctoStore doesn't know when you've claimed your account.