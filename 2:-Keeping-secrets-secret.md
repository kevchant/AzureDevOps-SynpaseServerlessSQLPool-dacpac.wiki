One thing that is important to realize when working with pipelines is that you need to avoid putting sensitive information about Azure Synapse inside your pipelines. 

A good example of how somebody can accidentally expose sensitive information can be found in my post '[Keep your Azure Synapse secrets secret in Azure DevOps](https://www.kevinrchant.com/2022/04/25/keep-your-azure-synapse-secrets-secret-in-azure-devops/)'.

In reality, there are a various ways you can keep sensitive information secure when working with pipelines within the Azure Pipelines service in Azure DevOps. Including the below methods:

1. Adding variables to a pipeline for use only in that pipeline.
2. Creating a variable group in the Library feature and adding secrets manually.
3. Creating a variable group in the Library feature and linking it to an [Azure Key Vault](https://docs.microsoft.com/en-us/azure/key-vault/general/basic-concepts?WT.mc_id=DP-MVP-5004032) service.
4. Adding a task in your pipeline to call Azure Key Vault and reference the secrets in the Key Vault as if they were variables.

Due to more companies requesting the use of Azure Key Vault options 3 and 4 may be more appealing to you.

For more information about the above feel free to read my post '[Keep your Azure Synapse secrets secret in Azure DevOps](https://www.kevinrchant.com/2022/04/25/keep-your-azure-synapse-secrets-secret-in-azure-devops/)'.