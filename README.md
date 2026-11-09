# Static Website Hosting with Azure Blob Storage

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Blob Storage](https://img.shields.io/badge/Blob_Storage-Static_Website-555?style=flat)

In this lab I deploy a public-facing website on Azure. Instead of building and maintaining a server to host a simple site, I use **Azure Blob Storage's static website** feature. This shows the idea behind PaaS (Platform as a Service) and serverless hosting: I focus on the content, and Azure handles the infrastructure.

## Build steps

1. Created a resource group and a storage account.
2. Enabled static website hosting on the storage account, which creates the `$web` container and a public website URL.
3. Uploaded an HTML file to the storage container.
4. Opened the website URL in a browser to confirm that the site was live.

## Why this approach

| | VM-hosted site | Blob Storage static site |
|---|---|---|
| Servers to patch | Yes | None |
| Cost | Pay for the VM even when idle | Pay for storage and bandwidth |
| Scaling | Manual | Handled by Azure |

## Video walkthroughs (Loom)

- [Lab introduction](https://www.loom.com/share/4a4aebff9de04cc990b5cf7cd01411bd)
- [Creating the resource group and storage account, and getting the website URL](https://www.loom.com/share/f8e27e654bfb4ba58efa0bd989491888)
- [Uploading the HTML file to the storage container and validating the deployed website](https://www.loom.com/share/d27da6a598e9479d8a76f3b05c7329dc)
- [Lab outro](https://www.loom.com/share/df47b647de7d4572ada33f19a050dbac)
