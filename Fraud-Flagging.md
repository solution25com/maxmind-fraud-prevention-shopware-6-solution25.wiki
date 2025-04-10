The MaxMind Fraud Prevention plugin provides both automatic and manual fraud detection options for flexible fraud management.
## Automatic Fraud Flagging
* Orders are automatically flagged if their fraud risk score exceeds the configured Risk Threshold.
* The order status changes to Fraud Review, prompting admins to investigate before proceeding.

## Manual Fraud Flagging
* If a suspicious order is not automatically flagged, admins can manually change its status in the order details view.
* Admins can switch the status between: 
    * Fraud Pass → Can be further updated to In Progress or Completed based on order processing.
    * Fraud Review → Requires further evaluation before finalizing the status.
    * Fraud Fail → Can be further updated to Cancelled if the order is confirmed fraudulent.

## Benefits
* Reduces manual work by automating fraud detection.
* Allows human oversight for cases where additional investigation is needed.
* Prevents chargebacks and losses by ensuring only legitimate orders are processed.