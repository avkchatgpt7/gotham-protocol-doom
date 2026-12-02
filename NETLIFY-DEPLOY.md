# Deploy Gotham Protocol to Netlify

The project is configured for Netlify in `netlify.toml`.

## Option A — deploy from GitHub (recommended)

1. Extract the project ZIP.
2. Push the extracted project folder to a new GitHub repository.
3. In Netlify, choose **Add new site → Import an existing project** and select that repository.
4. Netlify reads `netlify.toml` automatically:
   - Build command: `npm ci && npm run build`
   - Publish directory: `dist`
5. Deploy. The Vite single-file build embeds the app bundle into `dist/index.html`; the manifest, service worker and icons remain alongside it.

## Option B — build locally, then use Netlify Drop

From the extracted project folder, run:

```sh
npm ci
npm run build
```

Then drag the generated `dist` folder into Netlify Drop.

## Add it to the iPhone home screen

1. Open the deployed site in **Safari** on the iPhone.
2. Tap **Share**.
3. Choose **Add to Home Screen**.
4. Keep the suggested name or use **GOTHAM**; the supplied Dark Knight icon is already configured in the web app manifest.

Progress is saved locally in the browser on that device. Clearing Safari website data can clear local progress.

## Enable cross-device cloud backup (Supabase)

The app keeps its local save and can additionally synchronise the same campaign between your iPhone, iPad and MacBook through a private Supabase account.

1. Create a free project at [Supabase](https://supabase.com/).
2. In the Supabase project, open **SQL Editor**, paste and run `supabase/schema.sql` from this project.
3. In **Project Settings → API**, copy the Project URL and the publishable/anon public key. Never use a `service_role` or secret key in a browser app.
4. In Netlify, open **Site configuration → Environment variables** and add:
   - `VITE_SUPABASE_URL` = your Supabase Project URL
   - `VITE_SUPABASE_ANON_KEY` = your Supabase publishable/anon public key
5. Trigger a fresh deploy. These values are embedded at build time.
6. Open the deployed Gotham Protocol site, tap **Enable cloud backup**, create an account, and sign in. If email confirmation is enabled in Supabase Auth, confirm the email before signing in.
7. Sign in with the same account on all three devices. Existing local progress is merged into the cloud save on first connection; after that, changes sync automatically (typically within seconds).

The table uses row-level security: each account can read and write only its own save. Keep your password private. The app retains local browser storage as a fallback; cloud backup is not active until the Supabase project and Netlify environment variables are configured and redeployed.
