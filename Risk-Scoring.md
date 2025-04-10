The MaxMind Fraud Prevention plugin assesses each order using MaxMind’s fraud detection system and assigns a Fraud Risk Score ranging from 0.01 to 99.

## How It Works
* The plugin evaluates the risk score provided by MaxMind for each transaction.
* If the score exceeds your configured threshold, the order status is automatically set to Fraud Review for further inspection.
* If the score falls below the threshold, the order is marked as Fraud Pass, indicating it is considered safe.
* The Open and Cancel statuses are not used in this fraud detection workflow.

This automated risk assessment helps streamline fraud prevention while minimizing manual intervention.

