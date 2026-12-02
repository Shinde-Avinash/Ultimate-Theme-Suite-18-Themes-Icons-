# Publishing Guide: Glacial CF & Ember Script VS Code Theme Extension

This guide walks you through publishing your packaged `.vsix` extension to the **Visual Studio Code Marketplace** under the publisher **`avinashshinde`**.

**Marketplace Publisher Dashboard:**  
https://marketplace.visualstudio.com/manage/publishers/avinashshinde

---

## 1. Prerequisites

Before running any publish commands, ensure you have the following set up:

1. **Microsoft Account**  
   Sign in with the Microsoft account linked to your **`avinashshinde`** publisher profile.

2. **Azure DevOps Organization**  
   - Go to [https://dev.azure.com](https://dev.azure.com) and sign in with the same Microsoft account.
   - If you do not already have an organization, create one (any name works, e.g., `avinashshinde-dev`).

3. **Personal Access Token (PAT)**  
   `vsce` uses a PAT from Azure DevOps to authenticate with the Marketplace:
   - In Azure DevOps, click **User Settings** (top-right profile/gear icon) → **Personal access tokens**.
   - Click **+ New Token**.
   - Configure the token with these exact settings:
     - **Name:** `vsce-publish` (or any descriptive name)
     - **Organization:** **All accessible organizations** *(crucial — if restricted to a single org, publishing will fail)*
     - **Expiration:** Choose a custom duration (e.g., 90 days or 1 year).
     - **Scopes:** Select **Custom defined** → click **Show all scopes** at the bottom → expand **Marketplace** → check **Manage** (`vso.marketplace_manage`).
   - Click **Create** and **copy the token immediately** (you will not be able to view it again).

---

## 2. Packaging Review (Pre-Publish Checklist)

Before publishing, verify that your project meets all VS Code Marketplace requirements so it is not rejected:

1. **Verify `package.json` Fields**  
   Ensure your `package.json` includes:
   - `"publisher": "avinashshinde"` (must match your exact Publisher ID)
   - `"repository"`: e.g.
     ```json
     "repository": {
       "type": "git",
       "url": "https://github.com/avinashshinde/coldfusion-glacial-ember-themes.git"
     }
     ```
   - `"icon"`: A **128×128 PNG** image (e.g., `"icon": "icons/icon.png"`).  
     > **Important:** The VS Code Marketplace **rejects SVG icons** in `"icon"`; convert your theme logo to a `.png` file before publishing.
   - `"license"` (e.g., `"MIT"`) and a `LICENSE` file in the root directory.

2. **Verify `README.md`**  
   Ensure `README.md` is present in the root folder, has no broken relative links, and clearly describes both themes (**Glacial CF** and **Ember Script**) and icon themes.

3. **Inspect the Packaged `.vsix` Contents**  
   Run the following command to list every file that will be included in the package and confirm `node_modules` or temporary files are excluded:

   ```powershell
   npx vsce ls
   ```

   If you need to rebuild the `.vsix` after updating `package.json` or `icon.png`:

   ```powershell
   npx vsce package
   ```

---

## 3. Authentication (`vsce login`)

Log in to your publisher account from your project root using the PAT you created in Step 1:

```powershell
npx vsce login avinashshinde
```

When prompted for the **Personal Access Token**, paste your Azure DevOps PAT and press **Enter**. `vsce` will verify the token and store it locally for future publishes.

---

## 4. Publishing the Extension

### Option A: Publish Directly from Source (Recommended)
This builds and uploads the extension in one step:

```powershell
npx vsce publish
```

### Option B: Publish Your Pre-Built `.vsix` File
If you already generated and tested your `.vsix` file (for example `coldfusion-glacial-ember-themes-1.0.0.vsix`), publish it directly with:

```powershell
npx vsce publish --packagePath .\coldfusion-glacial-ember-themes-1.0.0.vsix
```

> **Note:** If you pass `--packagePath`, `vsce` uploads that exact `.vsix` archive as-is.

---

## 5. Post-Publishing Verification & Future Updates

### Verify on the Marketplace
1. Open your publisher dashboard:  
   **https://marketplace.visualstudio.com/manage/publishers/avinashshinde**
2. Your extension will initially show a **Verifying** status while Microsoft scans the package (usually **2–10 minutes**).
3. Once verified, the status changes to **Published** and becomes searchable inside VS Code's Extensions view (`Ctrl+Shift+X`).
4. Test installing the live Marketplace version from VS Code or PowerShell:
   ```powershell
   code --install-extension avinashshinde.coldfusion-glacial-ember-themes
   ```

### Updating the Extension (Version Bumping)
Whenever you make changes to your themes or icons, bump the semantic version in `package.json` and publish the update in one command:

- **Bug fix / color tweak (`1.0.0` → `1.0.1`):**
  ```powershell
  npx vsce publish patch
  ```
- **New feature / new file icons (`1.0.0` → `1.1.0`):**
  ```powershell
  npx vsce publish minor
  ```
- **Breaking change (`1.0.0` → `2.0.0`):**
  ```powershell
  npx vsce publish major
  ```
