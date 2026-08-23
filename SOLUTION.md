# LAB M7.03 - Rightsizing EC2 Instances

## Solution

This document records the implementation and verification of **Lab M7.03 - Rightsizing EC2 Instances**. The lab used Amazon EC2, IAM, AWS Systems Manager, CloudWatch Agent, CloudWatch Metrics, and AWS Compute Optimizer to assess instance utilization and perform rightsizing changes.

> **Region / account note:** Resource IDs and account-specific details shown in screenshots belong to the lab environment. They should not be reused in another AWS account.

---

## 1. Create the IAM Role and Instance Profile

An IAM role named `CloudWatchAgentRole` was configured for the EC2 instances. The role provides the permissions required for:

- Amazon CloudWatch Agent
- AWS Systems Manager
- CloudWatch logging/metrics access used by the lab

The role was attached to the EC2 instance profile so that the instances could publish custom CloudWatch metrics and receive SSM commands without requiring SSH access.

### Verification

The IAM console confirms that the role has the required policies attached, including:

- `AmazonSSMManagedInstanceCore`
- `CloudWatchAgentServerPolicy`
- `CloudWatchLogsPolicy`

![IAM role and permissions](screenshots/01-create-the-IAM-role-andrInstance-profile.png)

**Result:** IAM prerequisites were configured successfully.

---

## 2. Launch the EC2 Instances

Three EC2 instances were created for the rightsizing exercise and tagged with descriptive names.

The lab workload consisted of:

| Instance                       | Purpose                  | Initial / Lab Type |
| ------------------------------ | ------------------------ | ------------------ |
| `rightsizing-web-server`     | Web workload             | `t3.small`       |
| `rightsizing-api-server`     | API workload             | `c7i-flex.large` |
| `rightsizing-data-processor` | Data-processing workload | `m7i-flex.large` |

The instances were launched with the CloudWatch/SSM instance profile and lab tags.

### Verification

The EC2 console shows all three instances in the **Running** state.

![EC2 instances](screenshots/02-launch-three-ec2-instances-of-different-sizes.png)

**Result:** Three tagged EC2 instances were available for monitoring and testing.

---

## 3. Verify the CloudWatch Agent

The CloudWatch Agent was checked remotely through AWS Systems Manager using `AWS-RunShellScript`.

The verification command checked:

```bash
systemctl status amazon-cloudwatch-agent | head -5
```

The output showed the service as:

```text
Active: active (running)
```

for each instance.

![CloudWatch Agent verification](screenshots/03-verify-cloudwach-agent-Is-running.png)

**Result:** The CloudWatch Agent was running on all three EC2 instances and was ready to publish memory metrics to the `CWAgent` namespace.

---

## 4. Generate Synthetic Load

Synthetic CPU and memory load was started on the web-server instance through AWS Systems Manager.

The workload used:

```bash
stress --cpu 2 --vm 1 --vm-bytes 512M --timeout 600
```

This generates:

- two CPU workers
- one memory worker
- approximately 512 MB of allocated memory
- a 10-minute execution period

![Synthetic load command](screenshots/04-generate-synthetic-load-on-one-instance.png)

**Result:** A controlled workload was initiated on the web-server while the other instances remained comparatively idle.

---

## 5. Analyze CloudWatch Utilization

CloudWatch metrics were queried from the command line for CPU and memory utilization.

### CPU utilization

Observed output:

| Instance                       | Instance Type at Query Time |             Reported CPU |
| ------------------------------ | --------------------------: | -----------------------: |
| `rightsizing-web-server`     |                `t3.small` | `0.64187776547245757%` |
| `rightsizing-api-server`     |          `c7i-flex.large` |  `0.5249821390457972%` |
| `rightsizing-data-processor` |          `m7i-flex.large` |  `0.6041486828025118%` |

![CPU utilization](screenshots/05-analyze-utilization-with-cloudwatch-metrics-1.png)

### Memory utilization

Observed output:

| Instance                       |         Reported Memory |
| ------------------------------ | ----------------------: |
| `rightsizing-web-server`     |  `9.655142765899953%` |
| `rightsizing-api-server`     |  `5.857638949337883%` |
| `rightsizing-data-processor` | `2.4772080587603713%` |

![Memory utilization](screenshots/05-analyze-utilization-with-cloudwatch-metrics-2.png)

### Important interpretation

The command used in the lab sorts CloudWatch datapoints and returns only:

```text
[-1].Average
```

Therefore, the displayed number is the **latest 5-minute datapoint**, not the arithmetic average of the entire 30-minute interval.

That matters because the synthetic stress test may have already completed before the final datapoint was queried. The low CPU value shown for the web-server therefore does not prove that the stress workload failed. A more rigorous 30-minute average would require averaging all returned datapoints or requesting a single 30-minute period.

### Rightsizing signal

The API server and data processor show extremely low CPU and memory utilization. This is a strong indication of over-provisioning in the test workload and supports downsizing.

---

## 6. Check AWS Compute Optimizer

AWS Compute Optimizer was enabled with:

```bash
aws compute-optimizer update-enrollment-status --status Active
```

The CLI confirmed:

```json
{
    "status": "Active"
}
```

A recommendation query was then issued for the web-server instance.

![Compute Optimizer enrollment and query](screenshots/06-check-compute-optimizer-recommendations.png)

### Interpretation

Compute Optimizer does not normally generate useful recommendations immediately after enrollment. It requires an observation period before sufficient utilization history is available.

For this short-duration lab, the rightsizing decision was therefore based primarily on the CloudWatch measurements.

**Result:** Compute Optimizer was successfully enabled and queried, but CloudWatch data remained the primary source for the immediate lab analysis.

---

## 7. Rightsizing Analysis

Based on the lab measurements, the API server and data processor were clearly underutilized.

A practical lab recommendation is:

| Instance                       | Current Type       |            Observed CPU | Observed Memory | Recommendation                                                                                                                      |
| ------------------------------ | ------------------ | ----------------------: | --------------: | ----------------------------------------------------------------------------------------------------------------------------------- |
| `rightsizing-web-server`     | `t3.small`       | ~0.64% latest datapoint |          ~9.66% | Keep for the lab because it is the intentionally stressed workload; gather a longer observation window before production downsizing |
| `rightsizing-api-server`     | `c7i-flex.large` |                  ~0.52% |          ~5.86% | Downsize to`t3.micro`                                                                                                             |
| `rightsizing-data-processor` | `m7i-flex.large` |                  ~0.60% |          ~2.48% | Downsize to`t3.small`                                                                                                             |

### Approximate pricing reference from the lab instructions

Using the lab's approximate us-east-1 On-Demand figures:

| Instance Type      | Approx. Monthly Cost |
| ------------------ | -------------------: |
| `t3.micro`       |            `$7.59` |
| `t3.small`       |           `$15.17` |
| `c7i-flex.large` |           `$62.05` |
| `m7i-flex.large` |           `$70.08` |

Projected savings for the two recommended changes:

```text
API server:
$62.05 - $7.59 = $54.46/month

Data processor:
$70.08 - $15.17 = $54.91/month

Total projected monthly savings:
$54.46 + $54.91 = $109.37/month
```

> These figures demonstrate the rightsizing method using standard On-Demand pricing. Actual billing depends on region, pricing model, discounts, Free Tier eligibility, operating hours, and current AWS prices.

---

## 8. Implement Rightsizing Changes

The over-provisioned instances were stopped, modified to smaller instance types, and restarted.

The data processor was successfully changed to:

```text
t3.small
```

The terminal output confirms:

```text
Instance resized and running as t3.small
```

![Rightsizing implementation](screenshots/07-implement-rightsizing-changes.png)

The API server was also resized as part of the lab workflow, as confirmed in the final verification step.

**Result:** Rightsizing changes were applied successfully.

---

## 9. Verify Post-Resize State

The final EC2 query confirmed that all three instances were running with the intended post-rightsizing configuration.

Final state:

| Instance ID             | Name                           | State   | Type         |
| ----------------------- | ------------------------------ | ------- | ------------ |
| `i-029b6d4562439d3e4` | `rightsizing-web-server`     | running | `t3.small` |
| `i-009849e97b0fe49c1` | `rightsizing-api-server`     | running | `t3.micro` |
| `i-071d5311dd5266d0f` | `rightsizing-data-processor` | running | `t3.small` |

![Post-resize verification](screenshots/08-verify-post-resize-performance.png)

**Result:** All instances were running after the resize operation and the target instance types were verified successfully.

---

## Final Findings

The lab demonstrated the complete EC2 rightsizing workflow:

1. Created the IAM role and instance profile required by CloudWatch Agent and SSM.
2. Launched three EC2 instances representing different workload profiles.
3. Verified the CloudWatch Agent on all instances.
4. Generated controlled synthetic load on the web-server.
5. Collected EC2 CPU metrics and CloudWatch Agent memory metrics.
6. Enabled and queried AWS Compute Optimizer.
7. Identified underutilized instances using observed utilization.
8. Downsized the API server and data processor.
9. Verified the final instance types and running state.

### Final rightsizing result

```text
rightsizing-web-server     -> t3.small
rightsizing-api-server     -> t3.micro
rightsizing-data-processor -> t3.small
```

### Estimated monthly savings

```text
$109.37/month
```

based on the standard On-Demand example pricing supplied in the lab instructions.

---

## Technical Lessons Learned

- EC2 rightsizing should be based on observed workload utilization instead of original capacity assumptions.
- Native EC2 metrics provide CPU utilization, but memory utilization requires an agent such as the Amazon CloudWatch Agent.
- AWS Systems Manager allows remote administration without opening SSH access.
- Compute Optimizer is useful for evidence-based rightsizing, but it requires sufficient historical utilization data.
- A single low CPU datapoint is not enough for a production rightsizing decision. Production analysis should consider a representative period, peak utilization, memory, network, disk I/O, CPU credits for burstable instances, and workload seasonality.
- EC2 instance type changes require stopping the instance, modifying the type, and restarting it.
- Post-change verification is essential to confirm both the target instance type and workload health.

---

## Conclusion

The exercise successfully identified over-provisioned EC2 capacity and implemented rightsizing changes. The API server was reduced from `c7i-flex.large` to `t3.micro`, while the data processor was reduced from `m7i-flex.large` to `t3.small`. All instances were verified as running after the changes.

The exercise demonstrates how CloudWatch metrics, SSM, and Compute Optimizer fit into a practical FinOps workflow for reducing unnecessary EC2 spend while maintaining operational visibility.
