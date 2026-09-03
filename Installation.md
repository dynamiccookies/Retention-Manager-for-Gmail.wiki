# Installation

This page covers the complete manual installation. Instructions for configuring and using the application begin in [Getting Started](Getting-Started).

## Requirements

- A Gmail account
- Permission to create and authorize a standalone Google Apps Script project
- A desktop browser for the initial setup

No separate Google Cloud project is required. Do not manually add the Google Apps Script API or Gmail API. The manifest enables the Advanced Gmail service used by the application.

## 1. Download the release files

Open the [latest release](https://github.com/dynamiccookies/Retention-Manager-for-Gmail/releases/latest) and download these three files:

- `retention-manager.gs`
- `admin.html`
- `appsscript.json`

Use all three files from the same release. Mixing files from different versions can cause missing functions, incompatible settings, or authorization errors.

## 2. Create the Apps Script project

1. Open [Google Apps Script](https://script.google.com/).
2. Confirm that the account in the upper-right corner is the Gmail account the application will manage.
3. Select **New project**.
4. Rename the project to `Retention Manager for Gmail`.
5. Delete the sample `myFunction()` code from `Code.gs`.
6. Rename `Code.gs` to `retention-manager.gs`.
7. Paste the downloaded `retention-manager.gs` contents into that file.
8. Add an HTML file named `admin`.
9. Paste the downloaded `admin.html` contents into the HTML file.
10. Open **Project Settings**.
11. Enable **Show "appsscript.json" manifest file in editor**.
12. Return to the editor and replace the manifest with the downloaded `appsscript.json` contents.
13. Save the project.

Do not add a fourth source file unless the release instructions specifically require one.

## 3. Deploy the private administration page

1. Select **Deploy → New deployment**.
2. Select the gear beside **Select type**.
3. Choose **Web app**.
4. Enter `Advanced Settings` as the description.
5. Select **Execute as me**.
6. Set access to **Only myself**.
7. Select **Deploy**.
8. Approve the requested permissions if prompted.

Keep this versioned, non-test deployment active. The application discovers and stores the web-app URL automatically. The installer does not paste the URL into a setting or run a setup function.

## 4. Install the Gmail add-on

1. In Apps Script, select **Deploy → Test deployments**.
2. Locate the Google Workspace add-on test deployment.
3. Select **Install**.
4. Open or refresh Gmail.
5. Find the Retention Manager icon in Gmail's right sidebar.
6. Open the sidebar card.
7. Review and approve the requested permissions.

If Google displays **Google hasn't verified this app**, select **Advanced** and continue only if you obtained the code from this repository and have reviewed the requested permissions.

## 5. Allow automatic administration-page setup

The first sidebar opening creates a one-time trigger that discovers the active web-app deployment URL, stores it, and deletes itself.

If the sidebar temporarily displays **Advanced Settings — Setting Up…**:

1. Wait briefly.
2. Select **Refresh** in the card.
3. Confirm that the **Advanced Settings** button appears.
4. Open it and confirm that the private administration page loads.

No Apps Script function needs to be selected manually.

## 6. Confirm installation

Installation is complete when:

- The Retention Manager sidebar card opens in Gmail.
- The card shows schedule controls.
- **Advanced Settings** opens the administration page.
- The version link displays the installed release.

Continue with [Getting Started](Getting-Started) to choose a schedule, create the starter labels, and run the first scan.

## Multiple Google accounts

Google Apps Script web apps do not reliably support multiple signed-in Google accounts. During installation, verify the account shown in Apps Script and Gmail at every step.

If Advanced Settings opens a Google Drive access-error page, sign out of the other Google accounts and retry while signed in only to the account that owns the installation. An Incognito or private window signed into only that account is another option.

## Replacing an incomplete or older installation

Before reinstalling:

1. Disable the existing schedule if its sidebar still opens.
2. Uninstall old add-on test deployments from **Deploy → Test deployments**.
3. Archive obsolete web-app deployments under **Deploy → Manage deployments**.
4. Refresh Gmail and confirm that obsolete sidebar entries disappear.
5. Complete the installation steps above using one Apps Script project and one active web-app deployment.

See [Troubleshooting](Troubleshooting) if two sidebar icons remain or the card cannot load.
