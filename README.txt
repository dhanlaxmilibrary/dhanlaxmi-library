DhanLaxmi Library iPhone PWA
- Open index.html through an HTTPS host (GitHub Pages is suitable).
- On iPhone open the HTTPS site in Safari > Share > Add to Home Screen.
- Uses the same Supabase project and public publishable key as the Android v18.9 app.
- It reads/writes public.library_backup using the signed-in Supabase owner account.
- Important: first login imports the current cloud records; it does not overwrite an existing cloud row with empty local data.
- Keep the Android app and its data intact during testing. This is a first PWA build and needs live testing against your Supabase RLS policies before production use.
