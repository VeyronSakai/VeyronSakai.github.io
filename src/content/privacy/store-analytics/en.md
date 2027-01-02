# Privacy Policy

This Privacy Policy describes how Yuki Sakai ("the Developer") handles Google user data in the tool "StoreAnalytics" ("the Tool").

## 1. About the Tool

The Developer uses the Tool to compile the advertising revenue of their own apps. Only the Developer uses the Tool, and it is not offered to the public.

## 2. Information the Tool Accesses

Only when the Developer grants permission with their own Google Account, the Tool reads the following information from the Google AdMob API. The Tool uses read-only access (`https://www.googleapis.com/auth/admob.readonly`) and does not change any AdMob settings or data.

- The ID, currency, and time zone of the AdMob account
- The ID, name, operating system, and store ID of the apps registered in AdMob
- Daily estimated earnings, ad impressions, clicks, ad requests, and matched requests

The Tool does not obtain any information that personally identifies people who viewed the ads.

## 3. How the Information Is Used

The information is used only for the Developer to review and analyze the revenue of their own apps. It is not used to serve ads.

## 4. Storage and Protection

- The information is stored in BigQuery on Google Cloud, managed by the Developer.
- The token used to access the Google Account is stored as an encrypted secret in GitHub Actions.

## 5. Sharing with Third Parties

The information is never sold to third parties. The Tool uses Google Cloud and GitHub for storage and processing, and Anthropic's Claude for analysis and report writing. Information is sent to these providers' services to that extent.

## 6. Revoking Permission and Deleting Information

Permission can be revoked at any time from "[Third-party apps & services](https://myaccount.google.com/connections)" in the Google Account. Once it is revoked, the Tool can no longer obtain new information. Requests to delete stored information are accepted at the contact address in Section 8.

## 7. Changes to This Policy

This Policy may be changed without notice. Any changes take effect when posted on this page.

## 8. Contact

For inquiries regarding the Tool or this Policy, please contact:

- Contact: yuukisakai123@gmail.com

This Policy was originally written in Japanese. If there is any discrepancy between the Japanese version and this translation, the Japanese version prevails.
