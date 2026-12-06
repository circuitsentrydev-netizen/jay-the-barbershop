# KWA JAY — Unisex Salon

Responsive salon website and booking manager for KWA JAY in Durban.

## Customer booking
- Services: haircut and styling, fade and line-up, tapper fade, brush cut, beard grooming, women's styling, dye & rinse (R200), colour consultation and custom service.
- Customers choose salon or house-call service and provide the house-call address when needed.
- House-call pricing is quoted by Jay.
- Booking requests are stored in Supabase and assigned a booking code.
- The customer can send the same request to Jay on WhatsApp: +27 64 397 1791.
- A request remains pending until Jay confirms it.

## Admin dashboard
Open `/admin.html`. Jay can sign in to view bookings, search/filter requests, see house-call details and update booking status (pending, confirmed, completed or cancelled). Access is restricted to accounts explicitly added to `public.salon_admins`.

## Backend
- Supabase project: `kwa-jay-bookings`
- Tables: `public.bookings`, `public.salon_admins`
- Row Level Security is enabled. Public users can submit booking requests; only activated salon admins can view and manage bookings.
- The browser uses the Supabase publishable key; never put a service-role key in frontend code.

## Run locally
Open `index.html` in a browser or serve the repository with a static web server. Configure the Supabase project URL and publishable key in the page scripts if the backend project changes.

## Social
Jay's TikTok: https://www.tiktok.com/@jaykingamrani
