# Google Analytics 4 by Porter Metrics

Ask your website data in plain words. Claude finds which channels and landing pages bring visitors that convert, and where a drop began, without building an exploration.

## What you can ask

- "Where does the traffic that converts come from?"
- "My sessions fell last week. Which channel explains it?"
- "Which landing pages lose the most visitors?"
- "Compare key events this month against last month."
- "Create an audience of people who saw pricing and did not sign up."
- "Connect my GA4 property."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `find-drop` and `landing-pages`.
- **Skills:** ga4 reporting, ga4 audit and ga4 property setup, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `ga4-ecommerce-dashboard`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official Google Analytics APIs with the access you grant when you sign in. Through it, Claude can:

- **Read** properties, audiences, settings and reports.
- **Create** audiences, custom dimensions, custom metrics, data streams, properties and Google Ads links.
- **Change** key events, data streams and properties.
- **Delete** key events, properties, Google Ads links and user access. Deleting cannot be undone.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-google-analytics-4 --marketplace portermetrics/claude-porter-google-analytics-4-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the GA4 property you want to use.

Support: support@portermetrics.com
