# RefundRight — E-Commerce Refund Operations Platform

Scoped ServiceNow application (`x_2331823_refund_0`, v1.0.0) automating physical-goods returns, automated fraud risk scoring, warehouse inspections, payouts, and dispute overrides.

## Architecture
- **6 Custom Tables:** `Order`, `Refund Policy`, `Refund Request`, `Return Inspection`, `Payment Transaction`, `Dispute`
- **5 Script Includes:** `RefundEligibilityEngine`, `RefundInspectionService`, `RefundMockGateway`, `RefundPaymentService`, `RefundDisputeService`
- **8 Business Rules** & **1 Flow Designer Flow:** `RefundRight - Main Fulfillment Flow`
- **1 Scripted REST API:** `POST /api/x_2331823_refund_0/payment_gateway/refund` (`200`/`402`/`400`/`500` handling with idempotent duplicate-payout guards)
- **5-Page Unified Service Portal (`/refundright`):** `rr_home`, `rr_customer`, `rr_inspector`, `rr_manager`, `rr_admin`
- **Security:** 4 scoped roles (`.user`, `.inspector`, `.manager`, `.admin`) & 65 ACLs

## Installation
1. In your ServiceNow instance, navigate to **System Update Sets → Retrieved Update Sets**.
2. Click **Import Update Set from XML** and upload `sys_remote_update_set_9b80de3847599310cf29ae4b116d4375.xml`.
3. Preview and **Commit** the update set.

## Demo & Notes
- **Private PDI:** `https://dev499520.service-now.com/refundright` (login required)
- **Caveats:** Verify `RefundEligibilityEngine` and the `Refund Policy` column name (`hinh_value_threshold`) in your target PDI before committing.
