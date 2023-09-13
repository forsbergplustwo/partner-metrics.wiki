As a user of PartnerMetrics, we recommend adding your Shopify Partner API credentials to the app, so that it can automatically import your payouts data daily. This guide shows how to create your Shopify Partner API credentials in the Shopify Partner Dashboard.

_Note: To get historical data, use the CSV import feature first._

To connect the Shopify Partner API, you will need to get your Organization Id and setup an API access token.

### Organization Id

1. Login to your Shopify Partner Dashboard: https://partners.shopify.com/
2. Copy your organization id from the url in your browser address bar. Example: When logged in, I see the following url: `https://partners.shopify.com/12345` the numbers `12345` are your Organization Id.

### API Access Token

1. Login to your Shopify Partner Dashboard: https://partners.shopify.com/
2. Click on **Settings** in the menu
3. In the section **Partner API clients** click on **Manage Partner API clients**
4. Click on **Create API client**
5. Give it a name, this is just for your own reference. Example: `PartnerMetrics`
6. Enable permissions for:
- **View financials**
- **Manage apps**
- **Manage themes** (*optional)

_Note: The Shopify Partner API only allows **read** access to financial, app and theme data._

7. Click **Save**
8. Copy the provided **Access token**

![CleanShot 2023-09-13 at 15 41 23](https://github.com/forsbergplustwo/partner-metrics/assets/1411883/f2cca865-d655-4ba2-ba8e-130c1cb37965)


### Adding your credentials to PartnerMetrics

1. Login to your PartnerMetrics account: https://partnermetrics.io
2. Click **Partner API credentials** in the menu
3. Add your **Organization Id** and your **Access token**
4. Click **Save**

![CleanShot 2023-09-13 at 15 53 08](https://github.com/forsbergplustwo/partner-metrics/assets/1411883/5e7db59a-0880-4c22-ae97-cc96a70d8025)


Once done, PartnerMetrics will automatically import any new payments from Shopify on a daily basis.