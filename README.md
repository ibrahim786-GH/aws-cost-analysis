
# AWS Cost Analysis Using AWS Pricing Calculator

## 1. Introduction

Cloud cost management is an important part of designing
and maintaining applications in Amazon Web Services (AWS).
AWS provides a pay-as-you-go pricing model that allows
organizations to pay for the resources they consume.

This project explores AWS Lambda pricing using the AWS
Pricing Calculator to understand how different memory
configurations impact estimated operational costs.

The analysis also considers the impact of AWS Lambda
Free Tier allowances on monthly and annual costs.

## 2. Project Objective

The objective of this project is to:

- Understand the AWS Lambda pricing model.
- Learn how to use AWS Pricing Calculator.
- Understand the impact of AWS Free Tier allowances.
- Estimate monthly and annual AWS costs.
- Compare different Lambda memory configurations.
- Identify potential cost optimization opportunities.
- Understand the Cost Optimization pillar of the AWS
  Well-Architected Framework.

## 3. What Is AWS Pricing Calculator?

AWS Pricing Calculator is a free web-based tool that
allows users to estimate the cost of AWS services
before deploying resources.

It helps organizations:

- Plan cloud infrastructure budgets.
- Estimate monthly and annual operational costs.
- Compare different resource configurations.
- Identify potential cost-saving opportunities.
- Make informed architectural decisions.

## 4. What Is AWS Lambda?

AWS Lambda is a serverless compute service that allows
users to run application code without provisioning or
managing servers.

For the on-demand workload considered in this project,
AWS Lambda pricing is primarily based on:

- Number of requests.
- Allocated memory.
- Billed execution duration.
- Additional ephemeral storage, if applicable.

AWS Lambda also provides monthly Free Tier allowances
that can reduce the overall cost of running workloads.

## 5. Cost Analysis Scenario

A hypothetical organization uses AWS Lambda to process
2 million application requests per month.

The organization wants to understand how different
memory configurations impact its operational costs.

Three memory configurations are compared while keeping
all other workload assumptions constant.

| Parameter | Value |
|---|---|
| AWS Region | US East (N. Virginia) |
| Monthly requests | 2,000,000 |
| Average execution duration | 1000 ms |
| Architecture | x86 |
| Ephemeral storage | 512 MB |
| Pricing model | On-demand |
| AWS Lambda Free Tier | Applied |
| Currency | USD |

No AWS resources were deployed as part of this analysis.
All cost estimates were generated using AWS Pricing
Calculator.

## 6. AWS Lambda Free Tier

The AWS Pricing Calculator applied the following
monthly Free Tier allowances:

- 1,000,000 free requests.
- 400,000 GB-seconds of free compute usage.

Each configuration is evaluated independently,
assuming the full monthly Free Tier allowances are
available to the workload.

The first 512 MB of ephemeral storage does not
incur an additional storage charge.

These allowances reduce the total estimated
monthly cost of each configuration.

## 7. Configuration A - 512 MB

The first configuration uses 512 MB of allocated memory.

### Cost Breakdown

| Parameter | Value |
|---|---:|
| Allocated memory | 512 MB (0.5 GB) |
| Monthly requests | 2,000,000 |
| Execution duration | 1 second |
| Total compute usage | 1,000,000 GB-s |
| Free Tier compute allowance | 400,000 GB-s |
| Billable compute usage | 600,000 GB-s |
| Monthly compute charges | $10.00 |
| Monthly request charges | $0.20 |
| Monthly ephemeral storage charges | $0.00 |
| Total monthly cost | $10.20 |
| Estimated annual cost | $122.40 |

### AWS Pricing Calculator Evidence

![512 MB Cost Estimate](512mb-cost-estimate.png)

Configuration A has the lowest estimated monthly
cost among the three configurations.

## 8. Configuration B - 1024 MB

The second configuration uses 1024 MB of allocated memory.

### Cost Breakdown

| Parameter | Value |
|---|---:|
| Allocated memory | 1024 MB (1 GB) |
| Monthly requests | 2,000,000 |
| Execution duration | 1 second |
| Total compute usage | 2,000,000 GB-s |
| Free Tier compute allowance | 400,000 GB-s |
| Billable compute usage | 1,600,000 GB-s |
| Monthly compute charges | $26.67 |
| Monthly request charges | $0.20 |
| Monthly ephemeral storage charges | $0.00 |
| Total monthly cost | $26.87 |
| Estimated annual cost | $322.44 |

### AWS Pricing Calculator Evidence

![1024 MB Cost Estimate](1024mb-cost-estimate.png)

Configuration B provides additional memory and CPU
capacity but has a higher estimated operational cost
under the selected workload assumptions.

## 9. Configuration C - 2048 MB

The third configuration uses 2048 MB of allocated memory.

### Cost Breakdown

| Parameter | Value |
|---|---:|
| Allocated memory | 2048 MB (2 GB) |
| Monthly requests | 2,000,000 |
| Execution duration | 1 second |
| Total compute usage | 4,000,000 GB-s |
| Free Tier compute allowance | 400,000 GB-s |
| Billable compute usage | 3,600,000 GB-s |
| Monthly compute charges | $60.00 |
| Monthly request charges | $0.20 |
| Monthly ephemeral storage charges | $0.00 |
| Total monthly cost | $60.20 |
| Estimated annual cost | $722.40 |

### AWS Pricing Calculator Evidence

![2048 MB Cost Estimate](2048mb-cost-estimate.png)

Configuration C provides the highest memory allocation
but also has the highest estimated monthly cost under
the selected workload assumptions.

## 10. Cost Calculation Methodology

AWS Lambda compute costs are calculated using the
allocated memory, execution duration and number of
requests.

### Compute Usage Formula

Total Compute Usage (GB-s) =
Memory (GB) x Execution Duration (seconds) x Requests

### Example: 512 MB Configuration

Total compute usage:

0.5 GB x 1 second x 2,000,000 requests

= 1,000,000 GB-seconds

Billable compute usage after Free Tier:

1,000,000 - 400,000

= 600,000 GB-seconds

Monthly compute charges:

600,000 x $0.0000166667

= Approximately $10.00

Billable requests:

2,000,000 - 1,000,000

= 1,000,000 requests

Monthly request charges:

1,000,000 x $0.0000002

= $0.20

Total estimated monthly cost:

$10.00 + $0.20

= $10.20 USD

## 11. Cost Comparison

The following table summarizes the results obtained
from AWS Pricing Calculator.

All costs include the available AWS Lambda Free Tier
allowances.

| Configuration | Memory | Monthly Cost | Annual Cost |
|---|---:|---:|---:|
| A | 512 MB | $10.20 | $122.40 |
| B | 1024 MB | $26.87 | $322.44 |
| C | 2048 MB | $60.20 | $722.40 |

All costs are in USD.

Annual costs are calculated by multiplying the displayed
monthly estimates by 12, assuming consistent usage
and available monthly Free Tier allowances.


### Monthly Cost Visualization

![AWS Lambda Monthly Cost Comparison](monthly-cost-visualization.png)

*Figure 1: Estimated monthly AWS Lambda costs across three memory configurations, including AWS Free Tier allowances.*

## 12. Cost Analysis Findings

The results demonstrate that increasing AWS Lambda
memory allocation increases estimated compute costs
when the number of requests and execution duration
remain constant.

Configuration A, which uses 512 MB of memory, has
the lowest estimated monthly cost of $10.20.

Configuration C, which uses 2048 MB of memory, has
the highest estimated monthly cost of $60.20.

### Potential Cost Savings

By selecting Configuration A instead of Configuration C,
the organization could achieve the following estimated
cost savings under the selected assumptions:

- Monthly savings: $50.00
- Annual savings: $600.00
- Percentage cost reduction: 83.06%

Percentage cost reduction calculation:

($60.20 - $10.20) / $60.20 x 100

= 83.06%

However, increasing Lambda memory also increases the
CPU capacity allocated to the function. This may
reduce execution duration and improve application
performance.

Therefore, the lowest memory configuration is not
necessarily the most cost-efficient configuration
for every workload.

Performance testing would be required to determine
the optimal balance between cost and performance.

## 13. Cost Optimization Recommendations

Based on the results of this analysis, the following
recommendations can help organizations optimize their
AWS Lambda costs:

- Allocate memory based on actual workload requirements.
- Avoid unnecessary resource allocation.
- Monitor execution duration using Amazon CloudWatch.
- Evaluate available AWS Free Tier allowances.
- Review AWS usage and cost estimates regularly.
- Optimize application code to reduce execution duration.
- Conduct performance testing before making changes
  to production configurations.
- Use AWS Pricing Calculator to estimate costs before
  deploying new workloads.

## 14. AWS Well-Architected Framework

The AWS Well-Architected Framework provides architectural
best practices for designing and operating workloads
in the AWS Cloud.

This project primarily supports the Cost Optimization
pillar of the AWS Well-Architected Framework.

### Cost Optimization Pillar

The Cost Optimization pillar focuses on delivering
business value while avoiding unnecessary cloud
expenditure.

This project demonstrates the Cost Optimization
pillar by:

- Estimating cloud costs before deploying resources.
- Comparing different memory configurations.
- Identifying potential cost-saving opportunities.
- Evaluating the impact of resource allocation.
- Supporting informed architectural decisions.

The Performance Efficiency pillar is also relevant
because Lambda memory allocation affects available
CPU capacity and can influence execution duration.

Organizations should consider both cost and performance
when selecting an appropriate configuration.

## 15. Limitations

This analysis is based on estimated costs rather than
actual AWS billing data.

The following limitations apply:

- Execution duration is assumed to remain constant.
- No actual Lambda functions were deployed or tested.
- Each configuration assumes the full Free Tier
  allowances are independently available.
- Additional AWS services, taxes and other charges
  are excluded.
- Actual costs may vary depending on workload behavior,
  pricing changes and account-level usage.

## 16. Conclusion

This project demonstrates how AWS Pricing Calculator
can be used to estimate and compare AWS Lambda costs
before deploying cloud resources.

The analysis compared three memory configurations:
512 MB, 1024 MB and 2048 MB.

Based on the selected workload assumptions and
available AWS Free Tier allowances, the 512 MB
configuration provides the lowest estimated monthly
cost of $10.20.

Compared to the 2048 MB configuration, this represents
potential annual savings of $600 and a cost reduction
of approximately 83.06%.

The analysis demonstrates the importance of evaluating
cloud resource configurations, understanding AWS
pricing models and applying cost optimization
principles when designing cloud-based applications.

## 17. References

- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/)
- [AWS Pricing Calculator Documentation](https://docs.aws.amazon.com/pricing-calculator/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)

## Author

Ibrahim Quadri

Cloud Career University
