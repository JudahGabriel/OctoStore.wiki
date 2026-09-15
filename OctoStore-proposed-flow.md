# Publishing an app for the first time

At any time, developer can go [ms-octo.store/appsubmission/dashboard](https://ms-octo.store/appsubmission/dashboard) to see status of their submission.

1. [developer] includes ms-store-publish.json in repo
2. [OctoStore] scans GH for ms-store-publish.json, finds ms-store-publish.json -> creates record in DB. `DeveloperStep` = `LinkPartnerCenterAccount`
3. [OctoStore] sends email to admin notifying of new ms-store-publish.json, sends email to developer with "Click here to publish to the Store", which takes them to the OctoStore Publish page.
4. [developer] Clicks email link to go to OctoStore Publish page
5. [developer] On OctoStore Publish page, it shows step 1 (add ms-store-publish.json) is complete. Step 2 (link Partner Center account) is incomplete. There are 2 buttons: `Login with existing Partner Center account` and `Create new Partner Center account`. He clicks the latter, which opens in a new page.
6. [developer] Creates Partner Center account.
7. [developer] Back to the OctoStore Publish page, he clicks `Login with existing Partner Center account` -> MSAL to login -> Updates page to show step 2 is complete.
8. [OctoStore] Associates Partner Center account with GitHub user -> updates DB record to `DeveloperStep` = `InviteOctoStoreToPartnerCenter` and `PartnerCenterEmail` = [signed in email].
9. [developer] On OctoStore Publish page, step 3 (add OctoStore to tenant) shows as incomplete. Sees instructions with link to [add OctoStore Guest user](https://admin.cloud.microsoft/?#/GuestUsers) and a `Done, check users` button. Developer clicks link to add guest user.
10. [developer] Adds guest user for opensourceappsongithub@outlook.com
11. [developer] On Publish page, he clicks `Done, check user`.
12. [OctoStore] Updates DB record with `DeveloperStep` = `AssignDeveloperRoleToOctoStore`
13. [developer] On Publish page, he sees step 4 (add Developer role to OctoStore user) is incomplete. Sees instructions with link to add Developer role to OctoStore and "Done, check role". Developer clicks link to add role.
14. [developer] Adds developer role.
15. [developer] On Publish page, he clicks "Done, check role"
16. [OctoStore] Updates DB record with `DeveloperStep` = `AwaitingReview` and `Status` = `AwaitingAdminReview`
17. [OctoStore] navigates to page saying "Your submission is complete and is awaiting approval. Check the status of your app [link to status]. We'll also email you when your app is live in the Store." 
18. [OctoStore] send email to admin, "Action needed: [app name] is ready to be published in the Store". Body of the email has "Step 1: Publish the app in Partner Center [link to Partner Center] under the [developer account] tenant" and a second step, "Step 2: Once submitted, update the product ID in OctoStore [link to OctoStore admin page]". `Status` = 'AwaitingPartnerCenterReview` and `LastPartnerCenterReviewEmailTime` = `DateTimeOffset.Now`.
19. [admin] Admin clicks Partner Center link in the email and submits the app on behalf of the developer manually. Admin goes to OctoStore admin page and inputs the product ID and clicks Save, which updates the product ID and PartnerCenterSubmissionDate of the app submission in the database.
20. [OctoStore] Every hour, OctoStore scans app submissions with `Status` = `AwaitingPartnerCenterReview` and `LastPartnerCenterReviewEmailTime` < 12 hours ago. If one is found, email is sent to admin to check Partner Center review: "Action required: Check Partner Center review status for [app name]" with a link to Partner Center.
21. [admin] Admin receives email, clicks link and checks for Partner Center approval. If Partner Center is approved, admin goes to OctoStore admin page and marks the app as approved. `DeveloperStep` = `Completed`, `Status` = `Published`. 
22. [OctoStore] sends email to developer, "Congratulations: [app name] is live in the Microsoft Store", body contains a link to apps.microsoft.com/detail/[product id]".

The publish page should look similar to Cloudflare's DNS update steps page:

<img width="474" height="622" alt="image" src="https://github.com/user-attachments/assets/2d55ed33-ebd9-42e0-a371-85a496ecd189" />

For setting up a new Partner Center account, we should use the new Store developer page: https://storedeveloper.microsoft.com/en-US/onboarding