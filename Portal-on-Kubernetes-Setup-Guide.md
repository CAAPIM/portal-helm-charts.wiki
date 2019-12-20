## Objectives
Follow this setup guide to install API Portal version 4.4 or higher on your existing Kubernetes cluster, followed by setting up a tenant and enrolling a Gateway.

## Prerequisites
Go to the [Prerequisites](https://github.com/CAAPIM/portal-helm-charts/wiki/Prerequisites) page for instructions on installing and setting up all platform, client, infrastructure, and migration prerequisites.

## Step-by-Step Guide for Installing API Portal on Kubernetes
In order to successfully install API Portal, we recommend that you follow the sequence of steps as outlined:
1. [Configure License and Certificates](https://github.com/CAAPIM/portal-helm-charts/wiki/Configure-License-and-Certificates)
2. [Configure Values File](https://github.com/CAAPIM/portal-helm-charts/wiki/Configure-Values-File)
3. [Deploy Portal Helm Charts](https://github.com/CAAPIM/portal-helm-charts/wiki/Deploy-Portal-Helm-Charts)
4. [Create a New Tenant](https://github.com/CAAPIM/portal-helm-charts/wiki/Create-a-New-Tenant)
5. [Enroll a Gateway](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/post-installation-tasks/enroll-a-ca-api-gateway.html) ![image](https://img.icons8.com/small/1x/external-link.png)

## Additional Information
The following steps are optional depending on your setup:
* [Configure SMTP Server](https://github.com/CAAPIM/portal-helm-charts/wiki/SMTP-Server-Configuration): Set up an external mail server.
* [Migrate Jarvis Data](https://techdocs.broadcom.com/content/broadcom/techdocs/us/en/ca-enterprise-software/layer7-api-management/api-developer-portal/4-4/install-configure-and-upgrade/post-installation-tasks/migrate-jarvis-data.html) ![image](https://img.icons8.com/small/1x/external-link.png): Import your internal or external Jarvis server data into the new Druid analytics solution.

## Troubleshooting

For more information on troubleshooting, head over to the [Troubleshooting page](https://github.com/CAAPIM/portal-helm-charts/wiki/Troubleshooting-Guide).
