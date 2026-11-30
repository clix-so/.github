<p align="center">
  <img src="/assets/clix-github-banner.png" alt="Clix" width="100%" />
</p>

<h1 align="center">Clix has shut down</h1>
<p align="center">
  We shut down all Clix servers and services on November 30, 2026.<br />
  If you need push notifications or CRM marketing, please use <a href="https://notifly.tech/en">Notifly</a>.
</p>

<p align="center">
  <a href="https://notifly.tech/en">Notifly</a> •
  <a href="https://docs.notifly.tech/en">Notifly Docs</a> •
  <a href="https://notifly.tech/en/contact-sales">Contact Notifly</a> •
  <a href="https://youtube.com/@clix-so">YouTube</a> •
  <a href="https://x.com/clix_so">X</a> •
  <a href="https://www.linkedin.com/company/clix-so/">LinkedIn</a>
</p>

---

## Thank you

We started Clix to help small mobile app teams reach their users more easily. Along the way we got to build and run it alongside customers who inspired us, and your feedback and trust shaped the product. We're grateful for that.

In the end we couldn't make Clix financially sustainable. Running the service takes significant resources, and after changes on our team we can no longer keep it going.

## Please use Notifly

Push notifications are still an important way to stay in touch with your users, so we'd like to point you to [Notifly](https://notifly.tech/en). It is an enterprise-grade, integrated CRM marketing service run by the team that originally built Clix.

Notifly sends mobile and web push, in-app and web pop-ups, email, SMS, and webhooks from one place. You target users by their attributes and behavior, and build journeys that branch on what each user does. You can A/B test campaigns, follow their metrics day by day, and download the raw data. It also connects to Mixpanel and Amplitude. So far it has sent more than 2.4 billion messages for over 140 services, more than 6 million a day on average.

Notifly has SDKs for iOS, Android, React Native, and Flutter, the same platforms Clix supported, and for the web. The [Notifly docs](https://docs.notifly.tech/en) cover setup.

If you were a Clix customer, we can offer you one year of Notifly's Standard plan free of charge when you migrate. [Contact the Notifly team](https://notifly.tech/en/contact-sales) and tell them you're coming from Clix.

## If your app still includes a Clix SDK

The shutdown doesn't break your app. The SDK's calls still succeed, but nothing happens: no push notifications are sent, and no events or user data are stored. You can remove the SDK, or replace it with Notifly's, in your next release.

Requests to the server-side API, such as sending a message, now return `410 Gone`.

---

<p align="center">With gratitude,<br />The Clix team</p>
