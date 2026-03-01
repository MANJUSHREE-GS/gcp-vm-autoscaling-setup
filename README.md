# GCP VM Auto-Scaling Setup

## Overview

This project demonstrates the deployment of a Virtual Machine on Google Cloud Platform with:

* Managed Instance Group
* CPU-based autoscaling
* Firewall configuration
* IAM role-based access control

## Cloud Platform

Google Cloud Platform (Compute Engine)

## Configuration

* Region: asia-south1
* Machine Type: e2-micro
* OS: Ubuntu 22.04
* Autoscaling: CPU-based (Target 60%)
* Min Instances: 1
* Max Instances: 5

## Features Implemented

* VM deployment
* Instance Template
* Managed Instance Group
* Auto-scaling policy
* Firewall rule (Allow HTTP - Port 80)
* IAM role (Compute Viewer)
* Load testing using stress tool

## Load Testing

CPU load was generated using:

```
stress --cpu 4 --timeout 300
```

## Logs Verification

Autoscaling events verified using Logs Explorer:

* instance.insert
* instance.delete

## Architecture

See the architecture folder for design details.
