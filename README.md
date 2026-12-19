# RefundRight — E-Commerce Refund Operations Platform

Scoped ServiceNow application (`x_2331823_refund_0`, v1.0.0) automating physical-goods returns, fraud scoring, warehouse inspections, payouts, and disputes.

- **Architecture:** 6 custom tables, 5 Script Includes, 8 Business Rules, 1 Flow Designer flow (`RefundRight - Main Fulfillment Flow`), 5-page Service Portal (`/refundright`), 4 scoped roles, and 65 ACLs.
- **API:** `POST /api/x_2331823_refund_0/payment_gateway/refund` (`200`/`402` handling and duplicate-payout guards).
- **Demo PDI:** `https://dev499520.service-now.com/refundright` (private PDI — login required).
- **Notes & Caveats:** Exported from `sys_remote_update_set_9b80de3847599310cf29ae4b116d4375.xml`. Verify `RefundEligibilityEngine` and `Refund Policy` (`hinh_value_threshold` column name) in your target PDI before committing.
