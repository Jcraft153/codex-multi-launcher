# Codex Multi Launcher for Windows 11

Use a separate profile for each account or provider you want to run side by side. Each profile has its own app data and Codex configuration. For example, you can keep a personal window open while signing in to a work account in another window.

This guide follows the English interface in Windows build `v0.1.9-win.2`. The [original Chinese manual](https://jqymodi.github.io/codex-multi-launcher/manual.html) includes screenshots and instructions for multiple platforms. Use the Windows fork’s downloads below.

## Install and open your first window

1. Make sure the ChatGPT or Codex desktop app opens on its own. The launcher needs that app to start a profile.
2. Download the Windows x64 installer from the [Windows fork’s releases](https://github.com/Jcraft153/codex-multi-launcher-win11/releases), run Setup and open Codex Multi Launcher.
3. Select **Create Profile**. Give it a recognizable name, such as Work, and choose an icon color.
4. For a fresh start, leave **Inherit my default Codex config** and **Bring over existing chats** off. See below if you want to copy settings or conversations.
5. Under **Usage mode**, choose account login for a normal ChatGPT sign-in. For other modes, follow the instructions below before generating the profile.
6. Leave **Desktop app path** blank for automatic detection. Keep the default **Launcher directory** or choose a folder where you can save files.
7. Review the profile and select **Generate**. Select the profile on the dashboard, choose **Open** and sign in inside the new window. Repeat with a different profile name for your second account.

The dashboard shows your profiles and their running status. Use **Refresh** to update the list or **Reveal Files** to inspect the selected profile’s files.

## Copy settings or conversations

**Inherit my default Codex config** brings over settings such as plugins, MCP servers, trusted projects and feature flags. Check that those settings are appropriate for the new account.

To copy conversations during creation, enable **Bring over existing chats**. Under **Sync from**, select the current app or existing profiles. Choose **Projects only**, **Tasks only** for temporary tasks, or **All chats**. Review the sources before generating, especially when separating personal and work accounts. The new profile gets an independent copy.

## Choose a different sign-in method

**Subscription service** opens a separate service authorization flow. Select **Continue to authorization**, complete the steps on the service page and wait for **Authorization complete**. The service supplies the endpoint, model and credential. For a regular ChatGPT account, use account login instead.

**API key profile** lets you configure a provider manually.

1. Choose **Official OpenAI API key** or **Third-party Responses-compatible**. For a third-party service, enter the provider name and the API base URL supplied by the service.
2. Enter the key in **API key**. Select **Fetch Models** and choose a model, or type the exact model ID from your provider.
3. Select **Test Provider**. Check the Responses result even if the model list loaded. A service that only supports Chat Completions may list models but fail to run a conversation.
4. Continue to the launcher settings and generate the profile. Open it and send a short test message.

## Change or recover a profile

- **Change a provider.** Select the API profile, choose **Edit Provider**, update the settings and select **Save Provider**. Leave **New API key** empty to keep the current key. Reopen the profile to check the change.
- **Undo a configuration change.** Open **Advanced Info** and look under **Recent Config Backups**. Choose a snapshot from before the change and select **Restore**. These snapshots cover configuration only.
- **Hide and recover a profile.** Choose **Remove** to take it off the active list. To bring it back, enable **Show removed**, select the profile and choose **Restore**.
- **Delete permanently.** **Delete Permanently** erases the profile’s Codex home, app data, generated launcher and locally stored credential. This cannot be undone. Save anything you need first.

## Troubleshoot before reporting an issue

| Symptom | What to check |
| --- | --- |
| The profile cannot launch or save | In **Settings**, run **Run Diagnostics**. Check **Required to run** for the desktop executable and writable directories. Correct any failures and select **Check Again**. Missing optional tools alone do not block desktop launch. |
| The wrong app opens | Check the desktop app path and open the intended profile from the dashboard. If automatic detection fails, select the installed desktop executable explicitly. |
| A login screen appears | Account profiles require sign-in inside the isolated window. For API profiles, confirm you opened the generated profile and check its usage mode. |
| Requests reach the wrong endpoint | Check the selected profile’s provider type and Base URL against the provider’s documentation. Save the settings and reopen that profile. |
| No models appear | Enter a known model ID manually and run **Test Provider**. Some services do not expose a model list. |
| The test returns 401 or 403 | Verify the key belongs to the selected service and has access to the requested model. Check the endpoint and account permissions. |

If the problem persists, select **Copy Diagnostics** and [open a Windows bug report](https://github.com/Jcraft153/codex-multi-launcher-win11/issues/new/choose). Include the launcher version, Windows version, desktop app version, usage mode, steps to reproduce, expected result and actual result. Review diagnostics and screenshots before posting. Remove API keys, cookies, private paths, account details and conversation content.
