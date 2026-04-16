# Publishing an app for the first time

1. [developer] includes ms-store-publish.json in repo
2. [developer] can login to ms-octo.store to see status of their submission
3. [OctoStore] scans GH for ms-store-publish.json
4. [OctoStore] finds ms-store-publish.json -> creates record in DB
5. [OctoStore] validates ms-store-publish.json -> updates record in DB
6. [OctoStore] sends email to admin to reserve app name in our Partner Center account
7. [OctoStore admin][manual] Reserve app name in Partner Center, updates record in DB.
8. [OctoStore] creates a new link-only app submission for the app, updates record in DB.
9. [OctoStore] periodically scans app submission for updates from Partner Center team, updates record in DB.
10. [OctoStore] app is approved. Send email to ISV: "[Preview] your app in the Store. When you're ready, [publish your app to the Store]."
11. [developer] Clicks [publish your app]. They're taken to an OctoStore page [I have a Partner Center account] / [create a new account]
12. [developer] Clicks [create new account]. It opens in a new page and guides them through the account setup process (same as Rapid App Publish path).
13. [developer] Clicks [I have a Partner Center account]. They put in their Partner Center account email address. OctoStore updates record in DB.
14. [OctoStore admin][manual] Make app public, kick off app transfer to developer's partner center account. Update record in DB.
15. [OctoStore admin][manual] After transfer, send email to ISV with link to their app live on the Store. Update record in DB.

# Pushing new release from GitHub Releases to Store
TODO: figure this out. We can use the [Microsoft Store GitHub Action](https://learn.microsoft.com/en-us/windows/apps/publish/msstore-dev-cli/github-actions) to publish a new version of an app to the Store. However, it requires setting up a Entra ID and creating an Entra Application, adding secrets to the repo. That seems counter to the spirit of OctoStore, which is for pushing GitHub Releases to Store quickly and easily.