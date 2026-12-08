# HiveRH-Version 1

Static deployment for the HiveRH v17 browser application.

## Publish the application

1. Add the provided `HiveRH_v17_test.html` file to the repository root and name it `index.html`.
2. In **Settings > Pages**, choose **GitHub Actions** as the build and deployment source.
3. The workflow deploys the site after `index.html` is present on `main`.
4. Expected site URL: <https://akagahstephane-cloud.github.io/hiverh-version-1/>.

After the first successful deployment, add that HTTPS URL as the Supabase Auth **Site URL** and as an allowed redirect URL. Then create/confirm the authorized account and configure TOTP MFA in HiveRH.

## Security

The page uses a Supabase publishable client key. Never add a `service_role` key, SMTP password, or other server secret to this public repository. Keep HR records in Supabase and enforce access through the database policies and authenticated API.
