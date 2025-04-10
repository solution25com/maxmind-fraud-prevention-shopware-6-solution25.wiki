The order review process ensures that flagged orders are properly handled before being accepted or rejected.

## Steps in the Review Process
1. Order is placed – The customer completes checkout, and the plugin sends the order details to MaxMind.
1. Risk score is assigned – MaxMind returns a fraud risk score (0.01 to 99) based on multiple risk factors.

1. Status update in Shopware :
   > If the risk score is below the threshold, the order is automatically marked as Fraud Pass.

   > If the score is above the threshold, the order status changes to Fraud Review for manual inspection.
4. Manual review (if necessary) – Admins can analyze flagged orders and determine whether to approve or reject them.
1. At the top of the order, the fraud risk score is displayed. Based on this score, the admin can manually set the order status to either "Fraud Pass" or "Fraud Fail"
![424034641-e7117621-c0da-4a49-a4d2-eb9a5659e963](https://github.com/user-attachments/assets/51da9995-9ad7-4076-b22c-183cbadbcbf3)


## Admin View

In Orders > Orders Overview, store owners can quickly filter and review flagged orders, helping them take necessary action before processing payments or shipments.
