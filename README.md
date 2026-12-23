# Campus Market

A school-community marketplace starter built with React, Vite and Supabase.

## Included

- Email/password registration and login.
- Registration asks for full name and class/grade.
- Private student profile table (class is not public).
- Create and browse listings.
- Atomic purchase-request flow: an item is reserved and an order is created.
- Seller notification email containing the item, buyer name and buyer class.
- Orders visible to the buyer and seller.

## Important launch rules

This starter does **not** take, hold or process money. The Buy button creates a purchase request/reservation only. Any real-money payment must be arranged through a parent/guardian and approved school process. Get school and parent/guardian approval before allowing students to use this with real items or real payments. Do not collect payment-card details.

## 1. Create the Supabase project

1. Create a project at https://supabase.com.
2. Open **Project Settings → API**.
3. Copy the Project URL and `anon` / publishable key.
4. Copy `.env.example` to `.env` and fill in the values:

```env
VITE_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
```

Never put the Supabase `service_role` key in the React app or any `VITE_` variable.

## 2. Create database tables and security policies

In Supabase Dashboard, open **SQL Editor**, create a new query, paste all of `supabase/schema.sql`, and run it.

The SQL enables Row Level Security. Student class information is stored in `profiles` and is only readable by that student from the browser. The seller notification Edge Function uses server-side credentials to retrieve the seller email and order details.

## 3. Configure authentication

In Supabase Dashboard → **Authentication → URL Configuration**, set your local site URL to:

`http://localhost:5173`

For production, add your deployed site URL too.

For a school pilot, restrict who can register. For example, configure allowed email domains if your school provides managed email accounts. A domain check alone is not proof that the school has approved the marketplace.

## 4. Set up seller email notifications

This starter uses Supabase Edge Functions and Resend.

1. Install the Supabase CLI and sign in.
2. Link this folder to your project: `supabase link --project-ref YOUR_PROJECT_REF`
3. Set the email secrets:

```bash
supabase secrets set RESEND_API_KEY=re_your_key
supabase secrets set APP_FROM_EMAIL="Campus Market <notifications@your-verified-domain.com>"
```

4. Deploy:

```bash
supabase functions deploy notify-seller
```

You must verify a sending domain with Resend and use an approved sender address. Do not put the Resend API key in frontend code.

## 5. Run locally

```bash
npm install
npm run dev
```

Open the local URL Vite prints (usually `http://localhost:5173`).

## 6. Deploy

Deploy the Vite app to a static host such as Render. Add the two `VITE_SUPABASE_*` environment variables in the hosting dashboard. Also add the production URL to Supabase Auth redirect/site URL settings.

## Purchase flow

- Buyer clicks Buy.
- `purchase_item()` checks that the item is available and belongs to someone else, then reserves it and creates the order in one database transaction.
- The frontend calls `notify-seller` with the new order ID.
- The Edge Function verifies the signed-in buyer, checks the order belongs to them, obtains the seller's email server-side, and sends the email.
- The buyer and seller can see the order in My Orders.

## Before a real school pilot

- Ask school leadership and parents/guardians for written approval.
- Have an adult own the Supabase, hosting and email-provider accounts.
- Decide which students may register and verify school membership.
- Establish rules for allowed items, refunds, disputes, handover locations and safeguarding.
- Add an adult moderation/admin workflow before public launch.
- Consider adding order cancellation and seller confirmation before treating requests as completed.
- Do not expose student class, email or contact details on public listing pages.
