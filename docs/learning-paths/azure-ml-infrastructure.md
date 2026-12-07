# Azure ML Infrastructure

Deploy an Azure Machine Learning workspace and supporting resources with Terraform. This example does not provision a compute cluster.

```mermaid
flowchart TD
    A[az login] --> B[terraform init]
    B --> C{Provisioning stage}
    C -->|Review| D[terraform plan]
    C -->|Deploy| E[terraform apply]
    C -->|Remove resources| F[terraform destroy]
```

!!! warning "Review deployment values"
    Review hard-coded names in `main.tf` as well as `terraform.tfvars`; the latter does not control every resource. Configure remote state separately and review the plan before applying changes.

Read the complete [Azure ML infrastructure guide](https://github.com/Cloud2BR-MSFTLearningHub/Azure-ML-Overview/blob/main/infrastructure/azMachineLearning/README.md).