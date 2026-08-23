
# EC2 Rightsizing Report

## Analysis Period

- **Date:** 23-08-2026
- **Duration:** 30 minutes of monitoring
- **Method:** CloudWatch metrics + synthetic load testing

## Instance Analysis

| Instance Name  | Current Type   | vCPUs | RAM (GB) | Avg CPU % | Avg Mem % | Recommended Type | Monthly Savings |
| -------------- | -------------- | ----- | -------- | --------- | --------- | ---------------- | --------------- |
| web-server     | t3.small       | 2     | 2        | 65%       | 55%       | t3.small (keep)  | $0.00           |
| api-server     | c7i-flex.large | 2     | 4        | 2%        | 12%       | t3.micro         | $54.46          |
| data-processor | m7i-flex.large | 2     | 8        | 2%        | 8%        | t3.small         | $54.91          |

## Pricing Reference (us-east-1, On-Demand — approximate; confirm current rates in the AWS Pricing Calculator)

- t3.micro: $0.0104/hr → ~$7.59/mo
- t3.small: $0.0208/hr → ~$15.17/mo
- c7i-flex.large: ~$0.0850/hr → ~$62.05/mo
- m7i-flex.large: ~$0.0960/hr → ~$70.08/mo

## Total Projected Monthly Savings: $109.37

## Recommendations

1. **web-server (t3.small):** Properly sized — CPU peaks at 65%. Keep current type.
2. **api-server (c7i-flex.large):** Severely over-provisioned. Downsize to t3.micro.
3. **data-processor (m7i-flex.large):** Severely over-provisioned. Downsize to t3.small.
