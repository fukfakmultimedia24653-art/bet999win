Bet999win Website Package

Public pages:
- index.html: public home, game lobby and published news
- user.html: member Registration, Login, Forget Password and Profile
- reset-password.html: password recovery page
- login.html / admin.html: protected Admin area

Supabase:
- supabase-config.js contains the public publishable key only.
- Run supabase-member-registration-migration.sql in Supabase SQL Editor.
- Deploy supabase/functions/member-login/index.ts as Edge Function named member-login.
- Follow USERNAME-LOGIN-EDGE-FUNCTION-SETUP-BN.txt for Edge Function secrets and redirect URL settings.

Important:
- Do not put Supabase service_role key in browser files.
- Email confirmation behavior depends on Supabase Auth settings.
- Deposit/Withdraw are display-only and disabled pending a legitimate payment provider and secure server-side integration.
- Provider games remain Coming Soon until a real provider API is integrated.
- This package has not been deployed to the user's Netlify/Supabase accounts. Test registration, login, password reset, RLS and Admin access after deployment.

\nAdditional member UI:
- Logged-in profile now includes Deposit/Withdraw amount forms, separate history/status areas, and a Live Chat panel.
- These are UI placeholders only. No money request or chat message is transmitted until a secure server-side payment/chat provider is configured.
- Do not treat client-side display as transaction history or payment confirmation.

UI update:
- Home navigation switches between Registration/Login when signed out and Home/Profile when signed in.
- Added separate wallet.html with Deposit/Withdraw mode, bKash/Nagad/Rocket/Upay selection, amount field and History area.
- Profile has a photo preview selector and dedicated Deposit/Withdraw links.
- Wallet actions are intentionally display-only. No payment request, deposit, withdrawal, wallet credit or money movement is performed.
