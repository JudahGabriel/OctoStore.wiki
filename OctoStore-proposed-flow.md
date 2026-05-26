# Publishing an app for the first time

At any time, developer can go [ms-octo.store/appsubmission/dashboard](https://ms-octo.store/appsubmission/dashboard) to see status of their submission.

1. [developer] includes ms-store-publish.json in repo
2. [OctoStore] scans GH for ms-store-publish.json, finds ms-store-publish.json -> creates record in DB
3. [OctoStore] sends email to admin notifying of new ms-store-publish.json, sends email to developer with "Click here to publish to the Store", which takes them to the OctoStore Publish page.
4. [developer] Clicks email link to go to OctoStore Publish page
5. [developer] On OctoStore Publish page, it shows step 1 (add ms-store-publish.json) is complete. Step 2 (link Partner Center account) is incomplete. There are 2 buttons: `Login with existing Partner Center account` and `Create new Partner Center account`. He clicks the latter, which opens in a new page.
6. [developer] Creates Partner Center account.
7. [developer] Back to the OctoStore Publish page, he clicks `Login with existing Partner Center account` ->MSAL to login -> Updates page to show step 2 is complete.
8. [OctoStore] Associates Partner Center account with GitHub user -> updates DB record to `DeveloperStep` = `LinkPartnerCenterAccount` and `PartnerCenterEmail` = [signed in email].
9. [developer] On OctoStore Publish page, step 3 (add OctoStore to tenant) shows as incomplete. Sees instructions with link to [add OctoStore Guest user](https://admin.cloud.microsoft/?#/GuestUsers) and a `Done, check users` button. Developer clicks link to add guest user.
10. [developer] Adds guest user for opensourceappsongithub@outlook.com
11. [developer] On Publish page, he clicks `Done, check user`.
12. [OctoStore] Updates DB record with `DeveloperStep` = `InviteOctoStoreToPartnerCenter`
13. [developer] On Publish page, he sees step 4 (add Developer role to OctoStore user) is incomplete. Sees instructions with link to add Developer role to OctoStore and "Done, check role". Developer clicks link to add role.
14. [developer] Adds developer role.
15. [developer] On Publish page, he clicks "Done, check role"
16. [OctoStore] Updates DB record with `DeveloperStep` = `AssignDeveloperRoleToOctoStore` and `Status` = `AwaitingReview`
17. [OctoStore] navigates to page saying "Your submission is complete and is awaiting approval. Check the status of your app [link to status]. We'll also email you when your app is live in the Store."

The publish page should look similar to Cloudflare's DNS update steps page:

<img width="474" height="622" alt="image" src="https://github.com/user-attachments/assets/2d55ed33-ebd9-42e0-a371-85a496ecd189" />

For setting up a new Partner Center account, we should use the new Store developer page: https://storedeveloper.microsoft.com/en-US/onboarding