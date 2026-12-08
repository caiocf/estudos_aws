# API Gateway REST com VPC Link e NLB interno

Montei este lab para chamar uma aplicação PetStore atrás de um Network Load Balancer (NLB) interno. O cliente chama o endpoint REST do API Gateway e o VPC Link encaminha a requisição ao backend dentro da VPC.

`Cliente → API Gateway REST → VPC Link → NLB interno → EC2 (PetStore)`

A integração com o backend é privada. O endpoint REST que o cliente chama mantém a URL padrão do API Gateway.

## Recursos Criados

- **Utiliza o módulo `ec2-nlb`**:
    - Cria uma instância EC2 que hospeda uma aplicação PetStore.
    - Cria um Target Group e um NLB do tipo interno exposto na porta 80.
- **Cria um VPC Link** utilizando o ARN do NLB.
- **Cria uma API Gateway do tipo REST** usando o contrato OpenAPI do PetStore.
    - Utiliza o modelo `template_file` para passar as variáveis de URL do NLB e o ID do VPC Link para o `x-amazon-apigateway-integration`.
    - Cria um stage parametrizado chamado "dev".
    - Cria uma role para que a API Gateway possa escrever no CloudWatch e um grupo no CloudWatch.

### Observação

O módulo de rede usa a VPC padrão da conta. O provider primário da API está configurado para `us-east-1`.

## Pré-Requisitos

- Terraform 1.6.1 ou superior.
- Acesso configurado à AWS CLI e Terraform com permissões adequadas.

## Como Executar

### 1. Inicialização do Terraform

Para preparar o Terraform para execução, utilize:

```bash
terraform init
```

### 2. Planejamento do Terraform

Para revisar as mudanças propostas antes da aplicação, execute:

```bash
terraform plan
```

### 3. Aplicação das Alterações

Para criar a infraestrutura especificada, execute:

```bash
terraform apply
```

## Validar a integração

1. No console do **API Gateway**, abra a REST API criada pelo lab, vá a **Stages**, selecione o stage configurado em `ambiente_stage` (`dev` por padrão) e copie a **Invoke URL**.
2. Confira que o VPC Link `vpc-link-api` está disponível e que a instância aparece como **Healthy** no target group do NLB. A EC2 instala o Java e inicia o PetStore no primeiro boot, então o backend pode levar alguns minutos para responder.
3. Faça uma chamada à rota do contrato OpenAPI, usando um ID existente no PetStore:

```sh
INVOKE_URL="https://SEU_API_ID.execute-api.us-east-1.amazonaws.com/dev"
PET_ID="ID_EXISTENTE"
curl --include "${INVOKE_URL%/}/pets/$PET_ID"
```

O resultado esperado para um ID existente é **HTTP 200** com o JSON do pet. O API Gateway encaminha `GET /pets/{petId}` para `GET /v3/pet/{petId}` no backend. Se a integração não responder, confira o estado do VPC Link, a saúde do target group e se a aplicação iniciou na EC2.

## Limpeza dos Recursos

Quando os recursos não forem mais necessários, utilize o comando abaixo para evitar custos desnecessários:

```bash
terraform destroy
```
