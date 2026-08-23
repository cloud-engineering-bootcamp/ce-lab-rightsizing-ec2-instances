
# Lab M7.03 - Rightsizing EC2 Instances

## What I Did

- Launched 3 EC2 instances of different sizes (t3.small, c7i-flex.large, m7i-flex.large)
- Installed CloudWatch agent and collected CPU + memory metrics
- Ran stress tests to simulate varied workloads
- Analyzed utilization and created a rightsizing report
- Resized over-provisioned instances and verified operation

## Key Findings

- api-server (c7i-flex.large) averaged 2% CPU — downsized to t3.micro
- data-processor (m7i-flex.large) averaged 2% CPU — downsized to t3.small
- Projected monthly savings: $109.37 at standard on-demand rates ($0 actual cost — all types used are Free Tier eligible in this account)

## Screenshots

- cloudwatch-metrics.png
- rightsizing-report-table.png
- post-resize-verification.png
