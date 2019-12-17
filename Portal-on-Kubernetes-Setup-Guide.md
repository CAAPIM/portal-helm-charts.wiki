## Objectives
Follow this setup guide to install API Portal on your existing Kubernetes cluster.

## Prerequisites
Go to the [Prerequisites](https://github.com/CAAPIM/portal-helm-charts/wiki/Prerequisites) page for instructions on installing and setting up all platform, client, network, and migration prerequisites.

## Step-by-Step Guide for Installing API Portal on Kubernetes
In order to successfully install API Portal, we **strongly** recommend that you follow the sequence of steps as outlined. 
1. [Configure License and Certificates](https://github.com/CAAPIM/ephemeral-gateway-skeleton-repo) and set up the Gateway skeleton repository using the configuration instructions [here](https://github.com/CAAPIM/gateway-developer-skeleton-repo/wiki/Configure-Gateway-Skeleton-Repo).

1. [Configure Values File](https://github.com/CAAPIM/gateway-helm-charts) to configure Helm Charts and other CI/CD components with the instructions [here](https://github.com/CAAPIM/gateway-helm-charts/wiki/Install-Instructions)

1. [Deploy Portal Helm Charts](https://github.com/CAAPIM/example-environment-configuration-repo) and follow the instructions to configure WeaveWorks' Flux using the information [here](https://github.com/CAAPIM/example-environment-configuration-repo/wiki/Install-Instructions).

## Additional Information

### Using Your Own Gateway to Test
For the beta release of the Ephemeral Gateway, we suggest that you work with our own [test Gateway](https://github.com/CAAPIM/demo-gateway) first to get a basic understanding of the end-to-end workflow. For a real-world test of how any of your existing pre-configured Gateway solutions may benefit from the Ephemeral Gateway beta release, you're free to experiment with your own Gateways instead of the provided demo Gateway. However, note that you may need to reconfigure your existing Gateway policies or services to work with the Developer plugin. Here are our suggestions for getting your Gateway ready for an [export](https://github.com/CAAPIM/gateway-developer-plugin/wiki/Prepare-Gateway-for-Export).

### OTK
To install the OTK Bundle, follow this [OTK installation guide](https://github.com/CAAPIM/APIM-Gateway-Developer-Tools/wiki/OTK-Bundle-Installation-Guide)

### Weave Flux
To learn more information for Flux (how to view WeaveFlux logs, removing Flux from your cluster, etc), go to  [Additional Tools Information](https://github.com/CAAPIM/example-environment-configuration-repo/wiki/Additional-Tools-Information).

## Troubleshooting

For more information on troubleshooting, head over to the [Troubleshooting page](https://github.com/CAAPIM/gateway-helm-charts/wiki/Troubleshooting-Guide).
