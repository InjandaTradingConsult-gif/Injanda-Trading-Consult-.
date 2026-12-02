# Injanda Trading & Consult — Online Shop + Admin

## Files
- `index.html` storefront, login, customer sign-up and admin panel (one file)
- `config.js` Supabase URL and anon key (public by design; security comes from the RLS policies)
- `seed.js` sample categories, products and banners (no photos: add them in the admin)
- `supabase/schema.sql` database, policies, storage bucket and realtime (safe to run again)

## Go live (one central database, any number of devices)
1. Supabase > SQL Editor > paste `supabase/schema.sql` > Run.
2. Authentication > Users > Add user: email `123@admin.injanda.app`, password `123@injanda`, tick "Auto Confirm User".
   Typing `123` / `123` on the site logs in as this admin account.
3. Authentication > Providers > Email: turn off "Confirm email" if customers should sign up and use the site at once.
4. Put the URL and anon key in `config.js` (the `/rest/v1/` ending is removed automatically if you paste it).
5. Upload the `shop` folder to a static host over HTTPS (Netlify, Vercel, GitHub Pages).
6. Open the site, log in as admin, go to Dashboard > "Import sample data into database". This creates the
   categories, 40 sample products and 3 banners.
7. Add photos in the admin: Products > "Add product" (drop or paste images) or "Bulk add images", and
   Homepage banners > "Add banner". Photos are stored in Supabase Storage, so every device sees them.
8. Change the admin password in Supabase (Authentication > Users) before public launch.

## How the devices stay in sync
- Products, banners, categories, stock and quote requests live in Supabase.
- Storefront and admin refresh automatically when data changes (Supabase Realtime).
- Cart and wish-list are kept per browser on purpose.

## Fix profile (admin cannot log in on the website)
If the login window closes but the header still says "Log in", or the window shows
"This account has no profile row", run this in SQL Editor and then log in again:

```sql
insert into public.profiles (id, email, role)
select id, email, 'admin' from auth.users where email = '123@admin.injanda.app'
on conflict (id) do update set role = 'admin';
```

To test that the profile is readable for a logged-in user, run:

```sql
select * from public.my_profile();   -- returns your own row after logging in on the site
```

## Troubleshooting
- The status pill at the bottom-left shows the connection state. Click it to hide it.
- A red bar at the top means a JavaScript or database error; its message tells you what to fix.
- Without keys in `config.js` the site runs in demo mode (data stays in that browser only).
