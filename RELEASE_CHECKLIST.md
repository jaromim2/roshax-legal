# Section 7 release checklist

- [ ] Confirm legal company/owner name and business address.
- [ ] Confirm privacy and support email addresses.
- [x] Set the product minimum age to 12 and define parent/guardian approval for ages 12–17.
- [ ] Decide how the guardian receives and completes the secure consent link.
- [ ] Store consent timestamp, policy version, consent categories, and revocation status.
- [ ] Block activation and login for ages 12–17 until guardian consent is recorded.
- [ ] Add a separate consent choice for weight, nutrition, meal photos, AI estimates, and push notifications.
- [ ] Confirm nutrition AI provider, data transfer, retention, and consent wording.
- [ ] Decide retention periods for account, workout, weight, and diary data.
- [ ] Implement authenticated account deletion in the staging API.
- [ ] Add the deletion entry point to the native Profile screen.
- [ ] Publish the approved Privacy Policy and Terms on public HTTPS URLs.
- [ ] Add those URLs to the native Profile screen and App Store metadata.
- [ ] Test deletion with a disposable staging athlete and verify tokens, diary, weight, workout history, and push-token handling.
- [ ] Obtain owner/legal approval before treating the drafts as final.
