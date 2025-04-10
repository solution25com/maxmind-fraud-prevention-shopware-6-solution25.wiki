To maximize the effectiveness of the MaxMind Fraud Prevention plugin, follow these best practices for fraud detection and prevention.

## 1. Set an Appropriate Risk Threshold
* Choosing the right Risk Threshold is crucial for balancing fraud prevention and order approval.
* Setting it too low (e.g., 0.1) may result in many legitimate orders being flagged.
* Setting it too high (e.g., 99) may allow fraudulent transactions to pass unnoticed.
* It is recommended to set the threshold between 20 and 30 for optimal fraud detection.

## 2. Review Flagged Orders Carefully
* Orders marked as Fraud Review should always be manually inspected before processing.
* Check for red flags like:
  * Mismatched billing and shipping addresses.
  * Suspicious email domains or phone numbers.
  * Unusual purchase behavior, such as bulk orders from new customers.

## 3. Keep Your MaxMind Credentials Updated
* Ensure that your MaxMind Account ID and License Key are always valid.
* An expired or incorrect license key will prevent the plugin from retrieving risk scores.
* Regularly verify your credentials in Extensions > My Extensions > MaxMind Fraud Prevention.

## 4. Stay Updated with Plugin and API Changes
* Keep the plugin up to date to ensure compatibility with the latest versions of Shopware and MaxMind’s API.
* Updates often include security patches, bug fixes, and improvements to fraud detection accuracy.
* Regular maintenance ensures optimal fraud prevention without disruptions to your store’s operations.
