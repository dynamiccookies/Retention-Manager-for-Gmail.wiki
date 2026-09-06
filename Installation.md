This page covers the complete manual installation. Instructions for configuring and using the application begin in [Getting Started](Getting-Started).

## Requirements

- A Gmail account
- Permission to create and authorize a standalone Google Apps Script project
- A desktop browser for the initial setup

No separate Google Cloud project is required. Do not manually enable the Google Apps Script API or Gmail API. The supplied manifest enables the Advanced Gmail service used by the application.

## 1. Download the release files

Open the [latest release](https://github.com/dynamiccookies/Retention-Manager-for-Gmail/releases/latest) and download both files:

- `retention-manager.gs`
- `appsscript.json`

Use both files from the same release. Mixing versions can cause missing functions, incompatible settings, or authorization errors.

## 2. Create the Apps Script project

1. Open [Google Apps Script](https://script.google.com/).
2. Confirm that the account in the upper-right corner is the Gmail account the application will manage.
3. Select **New project**.
4. Rename the project to `Retention Manager for Gmail`.
5. Delete the sample `myFunction()` code from `Code.gs`.
6. Rename `Code.gs` to `retention-manager.gs`.
7. Paste the downloaded `retention-manager.gs` contents into that file.
8. Open **Project Settings**.
9. Enable **Show "appsscript.json" manifest file in editor**.
10. Return to the editor and replace the manifest with the downloaded `appsscript.json` contents.
11. Save the project.

The 0.8 series has no HTML file or web-app deployment. All administration is performed in native Gmail add-on cards.

## 3. Install the Gmail add-on

1. In Apps Script, select **Deploy → Test deployments**.
2. Locate the Google Workspace add-on test deployment.
3. Select **Install**.
4. Open or refresh Gmail.
5. Find the Retention Manager icon in Gmail's right sidebar.
6. Open the sidebar card.
7. Review and approve the requested permissions.

If Google displays **Google hasn't verified this app**, select **Advanced** and continue only if you obtained the code from this repository and reviewed the requested permissions.

## 4. Confirm installation

Installation is complete when:

- The Retention Manager sidebar card opens in Gmail.
- The card displays the Retention Scan panel and settings menu.
- Each settings item opens its own native card page.
- The version link at the bottom displays the installed release.

Continue with [Getting Started](Getting-Started) to choose a processing mode and schedule, create retention labels, and run the first scan.

## Replacing an incomplete or older installation

1. Disable the existing schedule if its card still opens.
2. Replace `retention-manager.gs` and `appsscript.json` with files from the same release.
3. Save the project.
4. In **Deploy → Test deployments**, uninstall and reinstall the Google Workspace add-on test deployment.
5. Refresh Gmail completely.
6. Open the card and approve any newly requested permission.

Do not create or update a web-app deployment for version 0.8.0. See [Troubleshooting](Troubleshooting) if two sidebar icons remain or the card cannot load.
