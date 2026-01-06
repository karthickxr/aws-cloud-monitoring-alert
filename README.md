# AWS Cloud Monitoring & Auto-Alert System

## Project Overview
This project demonstrates how to monitor an AWS EC2 instance and
automatically receive alerts when CPU utilization crosses a defined threshold.
It is designed using AWS Free Tier services and focuses on real-world
monitoring and alerting practices.

## AWS Services Used
- Amazon EC2
- Amazon CloudWatch
- CloudWatch Alarms
- Amazon SNS
- IAM

## Architecture
1. An EC2 instance is launched in AWS.
2. CloudWatch monitors CPU utilization metrics.
3. A CloudWatch Alarm is configured with a threshold.
4. Amazon SNS sends email notifications when the alarm is triggered.

## Key Learnings
- Understanding EC2 monitoring
- Working with CloudWatch metrics and alarms
- Setting up SNS for notifications
- Cost-aware cloud usage using AWS Free Tier

## Project Status
Completed. Resources were stopped and cleaned up to avoid billing.
