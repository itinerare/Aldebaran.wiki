# Stripe Setup

If you don't already have one, you'll need to make a [Stripe](https://stripe.com) account and complete relevant setup there first! 

Beyond basic required account setup, for the purposes of invoicing via Aldebaran it's recommended you customize:
- [Invoice template](https://dashboard.stripe.com/settings/billing/invoice)
    - If you want to set a default memo or footer, this is the place to do so, as this is not handled within Aldebaran.
    - Note that the default setting for days before an invoice is due *is* configured within Aldebaran.
- [Public business information](https://dashboard.stripe.com/settings/public)
    - Aside from modifying what exactly of your own info is displayed on your invoices and used for customers' credit card statements, this is also where you supply a few links to your site, including privacy policy and terms of service.
- [Branding settings](https://dashboard.stripe.com/account/branding), with a mind specifically to the Invoice payment page and Invoice PDF.
    - This changes how the invoices sent via Stripe look! It's not required, strictly speaking, but is nonetheless recommended.

## API and Webhook Setup

In order to connect Aldebaran to your Stripe account, you will need your __secret API key__; you can access this via the [API keys](https://dashboard.stripe.com/webhooks) page.

You will also need to create a webhook; this will allow Stripe to inform Aldebaran when invoices are paid. You can do this via the [Webhooks](https://dashboard.stripe.com/webhooks) page.

- Click "Add an endpoint"
- For "Endpoint URL", provide `https://site-name.com/admin/webhooks/stripe`, substituing in your own domain name
- Optionally, enter a description
- Select "Events on your account"
- If there is an option to select an API version, ensure that you select "latest" or 
2022-11-15
- Click "Select events"
    - Enter `invoice.payment_succeeded` into the search box, and check the corresponding event
    - Click "Add events"
- Click "Add endpoint"

You will be taken to the dashboard for your new webhook! In order to allow Aldebaran to verify that incoming requests to this webhook are coming from Stripe, you'll need to get the __Signing secret__ here.

Add the following to your live site's .env file, substituting in your secret key and webhook signing secret:

```
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
```

## Configuration

To finish enabling Stripe integration features, find the entry for Stripe in `config/aldebaran/commissions.php`, under "Payment Processors". Ensure that Stripe is enabled as a payment processor overall, and enable the integration features under `integration`. If desired, change the number of days before invoices are considered due here as well.

As with inital setup, commit the config file changes in your Git client and push them to your server. If the hooks have been set up correctly, you should see the effects on the live site after it's done. If not, and there were no errors, you may need to run `php artisan optimize` once or twice in your SSH client.

In your site's admin panel, if you have pre-existing commission classes, ensure that you supply at minimum a product name to be used on outgoing invoices. You can also customize this per commission category, type, and individual commission if you so desire, but as the class' information is used if none of those are set, it's required to do so here. You may also set a tax category code if desired and/or the appropriate code is different from your Stripe account's default. A link is provided to Stripe's documentation for these, and the label for the currently set code is displayed below the field if it is set (for convenience).

From there, you should be able to send invoices for payments for any commissions using Stripe as their payment processor via Aldebaran, and Stripe should in turn inform it when those invoices are paid!