KHAMALESH FARM AI - FULL SOURCE
Files:
- index.html: complete front-end website
- supabase/functions/farm-ai-test/index.ts: Supabase Edge Function

SETUP
1. Deploy the Edge Function with the exact name: farm-ai-test.
2. In Supabase Dashboard, open Edge Functions > farm-ai-test and paste index.ts, then deploy.
3. Open index.html / publish it on your website.
4. In AI Control Centre, enter:
   https://YOUR_PROJECT_REF.supabase.co/functions/v1/farm-ai-test
   and your Supabase publishable key (or legacy anon key).
5. Save settings, then press Test connection.

SECURITY
- Never put the service_role key in index.html.
- Do not share keys in chat or screenshots.
- The browser stores the publishable key locally on that device.
- This Edge Function is a small rule-based knowledge assistant, NOT a generative AI model. It does not use a paid AI API.
- Marketplace, farmer registration and records use local browser storage, not Supabase cloud tables.
- Photo tools save notes/filename only; they do not perform AI image diagnosis.
- Irrigation Planner has been removed; Satellite Groundwater Information is included instead.
