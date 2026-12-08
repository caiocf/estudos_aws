# Estudos AWS

![AWS Logo](https://upload.wikimedia.org/wikipedia/commons/9/93/Amazon_Web_Services_Logo.svg)

Criei este repositório para registrar meus estudos de AWS na prática. Aqui reúno o código dos labs, os passos de execução e exemplos de como conferir o resultado.

## Labs em destaque

- [Outbox com Aurora PostgreSQL e MSK Connect](msk/msk-kafka-connect/Readme.md) — insira um evento no PostgreSQL e acompanhe a mensagem até o tópico Kafka.
- [Mascaramento de dados no Redshift](redshift/simple-table-load-and-mask/Readme.md) — compare o resultado da mesma consulta para os perfis de RH e Operações.
- [Logs do API Gateway entre contas](applications/cloudwatch-logs-cross-account-apigw/README.md) — faça uma chamada à API e acompanhe a entrega dos logs a um stream Kinesis em outra conta.

## Catálogo

| Trilha | Pastas |
| --- | --- |
| Dados e analytics | [Bancos de dados](databases/), [Glue](glue/), [Kinesis](kinesis/), [Lake Formation](lakeformation/), [MSK](msk/), [QuickSight](quicksight/) e [Redshift](redshift/) |
| Operações e segurança | [AWS Budgets](aws-budgets/), [AWS Config](aws-config/), [Comandos da AWS CLI](commands/), [IAM](iam/) e [OpenSearch](opensearch/) |
| Redes e entrega de conteúdo | [CloudFront](cloudfront/), [Route 53](route53/) e [VPC](vpc/) |
| Aplicações e computação | [Aplicações](applications/), [EC2](ec2/), [ECS](ecs/), [EKS](eks/) e [Lambda](lambda/) |
| Armazenamento | [S3](s3/) e [Storage Gateway](storage_gateway/) |

## Como começar

```bash
git clone https://github.com/caiocf/estudos_aws.git
cd estudos_aws
```

Escolha um lab e consulte o README dele para ver os pré-requisitos, a configuração e os passos de execução e limpeza.

## Contribuindo
Contribuições são bem-vindas! Se você tiver melhorias ou novos exemplos para adicionar, por favor, faça um fork do repositório, crie um novo branch e envie um pull request. Para mudanças maiores, abra uma issue primeiro para discutir o que você gostaria de mudar.

## Licença
Este projeto é licenciado sob a licença MIT.

## Apoie-me

<p align="center"><h6>Support me</h6></p>

<p align="center">
  <a href="https://www.paypal.com/donate/?business=3YHDFH2J8SHEG&no_recurring=0&currency_code=USD"><img src="https://img.shields.io/badge/paypal-support-blue.svg"/></a>
</p>

---

Sinta-se à vontade para explorar e aprender com os exemplos fornecidos neste repositório. Bom aprendizado!
