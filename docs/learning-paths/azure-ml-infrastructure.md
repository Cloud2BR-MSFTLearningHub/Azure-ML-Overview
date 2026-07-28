# Azure ML Infrastructure

Deploy an Azure Machine Learning workspace, compute clusters, and supporting resources with Terraform.

```mermaid
flowchart TD
    A[az login] --> B[terraform init]
    B --> C{Provisioning stage}
    C -->|Review| D[terraform plan]
    C -->|Deploy| E[terraform apply]
    C -->|Remove resources| F[terraform destroy]
```

!!! warning "Review deployment values"
    Update `terraform.tfvars` with environment-specific values and review the plan before applying changes.

Read the complete [Azure ML infrastructure guide](https://github.com/Cloud2BR-MSFTLearningHub/Azure-ML-Overview/blob/main/infrastructure/azMachineLearning/README.md).