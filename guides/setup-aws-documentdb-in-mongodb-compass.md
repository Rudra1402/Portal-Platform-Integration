## Overview

We can access AWS DocumentDB locally using SSH tunneling through an EC2 bastion host in the same VPC, as DocumentDB is VPC-private and does not support public IPs. For GUI access, MongoDB Compass must be installed on the local machine.

## Prerequisites

- AWS DocumentDB cluster (resides exclusively within a VPC and cannot be accessed directly)
- AWS EC2 Bastion Host (residing in the same VPC as the DocumentDB cluster)
- `global-bundle.pem` file downloaded directly from AWS (contains the CA certificates used by AWS services to establish secure, verified SSL/TLS connections)
- EC2 .pem key pair (private key) from the AWS EC2 console (used for SSH authentication to securely connect to the bastion host)
- [Optional] Store the global-bundle.pem and EC2 .pem key files in /Users/<mac-username> (this path is referenced in the MongoDB connection URI in the Steps section)
- MongoDB Compass installed locally to access the DocumentDB databases via GUI

## Steps

- Open MongoDB Compass → Create a New Connection
- Use the following sample connection URI:
```
mongodb://<master-username>:<master-password>@<document-db-cluster-endpoint>:27017/
?tls=true
&tlsCAFile=/Users/<mac-username>/global-bundle.pem
&tlsAllowInvalidHostnames=true
```
- Enter the connection URI in the URI field. Expand Advanced Connection Options — the URI should automatically populate the General, Authentication, and TLS/SSL sections. However, the Proxy/SSH section still needs to be configured.
- Navigate to Proxy/SSH and select SSH with Identity File.
- Provide the following details:
  - SSH Hostname: Bastion host public DNS or IP
  - SSH Port: 22 (auto-filled)
  - SSH Username: Default system user on the EC2 instance (typically ec2-user for Amazon Linux AMI)
  - SSH Identity File: Upload the EC2 .pem key pair file
- If you want to connect to the database in your API service then run this command in a separate terminal and keep the terminal running - `ssh -i ~/path-to-ec2-key-pair.pem -L 27017:<document-db-cluster-url>:27017 <ec2-user>@<ec2-ip-addr>.compute-1.amazonaws.com -N`

## Summary

The above steps should allow you to connect to an AWS DocumentDB cluster locally using MongoDB Compass via an EC2 bastion host.

## Notes

AWS DocumentDB is MongoDB-compatible, but it is not MongoDB.
