You can manage deployments to multiple environments when you use YAML pipelines in Azure Pipelines. For example, you can make sure that an approval is required before a pipeline deploys to a production environment.

You can use Environments feature in Azure Pipelines to setup these different environments. Afterwards, you can specify a large number of approvals and checks for each environment.

To specify these environments in YAML Pipelines you use [deployment jobs](https://docs.microsoft.com/en-us/azure/devops/pipelines/process/deployment-jobs?view=azure-devops&WT.mc_id=DP-MVP-5004032). You can see an example of a deployment job in this template.

You can read more about this in a post I wrote called [One YAML pipeline for many Azure Synapse environments in Azure DevOps](https://www.kevinrchant.com/2022/05/02/one-yaml-pipeline-for-many-azure-synapse-environments-in-azure-devops/).