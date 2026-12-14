# Deployment and Android rebuild

Workflow: test locally → push to GitHub → check Vercel → rebuild and run Android

## 1. Publish the update to Vercel

In PowerShell, open the Nuxt project folder containing `nuxt.config.ts`.

1. Run the app locally and test the change:

   ```powershell
   npm run dev
   ```

2. Review and commit the files you changed. For the current update, that might only be `app/app.vue`:

   ```powershell
   git status --short
   git add app/app.vue
   git diff --cached
   git commit -m "Update Quick Notes layout and add logout"
   git push
   ```

   Stage any other source files you intentionally changed before committing. Keep `.env` and generated build files out of the commit.

3. In [Vercel](https://vercel.com), open **Deployments** and wait for your commit to show **Ready** under **Production**.

   If you pushed a feature branch, merge it into the configured production branch, usually `main`, to update the live site.

4. Open Quick Notes on Vercel and test the updated feature. Keep Vercel on the Nuxt server build so it can serve `/api/summary`.

## 2. Update the app in Android Studio

1. In the Nuxt project folder, generate the Android web files. Set the API URL in the same PowerShell window so the bundled app sends summary requests to Vercel:

   ```powershell
   $env:NUXT_PUBLIC_SUMMARY_API_BASE = 'https://quick-notes-neon.vercel.app'
   npx nuxt generate
   Remove-Item Env:NUXT_PUBLIC_SUMMARY_API_BASE
   ```

2. Once generation succeeds, copy the contents of `.output/public` into `quick-notes-mobile-demo/www`, replacing the previous build files.

   Confirm that the new file exists at `quick-notes-mobile-demo/www/index.html`.

3. Open a terminal in `quick-notes-mobile-demo` and run:

   ```powershell
   npx cap copy android
   ```

   If you added or changed a native [Capacitor](https://capacitorjs.com/) plugin, use `npx cap sync android` instead. `sync` copies the web build and updates native dependencies.

4. In Android Studio, select your emulator and click **Run**.

   If the project is closed, open it first from `quick-notes-mobile-demo`:

   ```powershell
   npx cap open android
   ```