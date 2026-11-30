# AV2 – Cloud Solution Challenge | E-commerce Escalável na AWS

> **Disciplina:** Arquitetura de Software e Computação em Nuvem  
> **Tema escolhido:** E-commerce (loja virtual escalável)  
> **Equipe: Erik Menezes 01848032 / Wesley Gonçalves 01849581 / Thales Tadeu 01857106 / Edilane frança 01819721 / Daniel Duarte 01847432 / Lucas de Paiva - 01812360
> **Tipo de projeto:** Planejamento e documentação — sem implementação ou contratação de serviços AWS.

## Visão geral

Este projeto propõe uma arquitetura na Amazon Web Services para um e-commerce com catálogo, cadastro de clientes, carrinho de compras, pedidos e administração. A solução prioriza elasticidade em períodos promocionais, disponibilidade, segurança e rastreabilidade, utilizando serviços gerenciados da AWS.

O problema central é que um data center tradicional com capacidade fixa pode tornar-se insuficiente em picos de tráfego e custoso durante períodos ociosos. A proposta segmenta infraestrutura de rede, servidores de aplicação e dados, distribuindo cargas de trabalho em duas Zonas de Disponibilidade.

**Nota sobre a entrega:** o enunciado fornecido cita 30/11/2026 e 07/12/2026. Confirmar a data definitiva com o professor. Conforme atualização da turma, não haverá slides nem apresentação oral.

## Objetivos

- Projetar um e-commerce que suporte crescimento de tráfego por escalabilidade horizontal.
- Distribuir aplicação e banco relacional entre duas Zonas de Disponibilidade.
- Isolar a aplicação e o banco de dados em sub-redes privadas.
- Separar mídias, carrinhos e dados transacionais segundo suas necessidades.
- Monitorar métricas e logs para identificar incidentes e apoiar Auto Scaling.
- Comparar custos, segurança, disponibilidade e operação com infraestrutura local.

## Requisitos funcionais

| Código | Requisito | Descrição |
|---|---|---|
| RF01 | Catálogo | Exibir, pesquisar e filtrar produtos com preços, fotos e estoque. |
| RF02 | Cadastro | Cadastrar clientes, administradores e endereços; autenticar usuários. |
| RF03 | Carrinho | Adicionar, alterar e excluir itens e preservar carrinho temporariamente. |
| RF04 | Pedidos | Confirmar pedidos, validar estoque e gerar comprovante de pedido. |
| RF05 | Administração | Permitir cadastro/atualização de produtos, estoque e imagens. |

## Requisitos não funcionais

| Código | Requisito | Proposta |
|---|---|---|
| RNF01 | Elasticidade | Ajustar a quantidade de instâncias EC2 com Auto Scaling. |
| RNF02 | Disponibilidade | Utilizar duas Zonas de Disponibilidade com balanceamento e RDS Multi-AZ. |
| RNF03 | Segurança | HTTPS, IAM, permissões mínimas e sub-redes privadas para aplicação e RDS. |
| RNF04 | Integridade | Transações ACID no PostgreSQL para pedido e alteração de estoque. |
| RNF05 | Observabilidade | CloudWatch para logs, métricas, dashboards e alarmes. |

## Diagrama da arquitetura

![Diagrama de arquitetura AWS Multi-AZ](docs/arquitetura-aws.png)

- [Abrir versão editável no diagrams.net / draw.io](docs/arquitetura-aws.drawio)
- [Ver desenho em SVG](docs/arquitetura-aws.svg)
- [Ler a descrição detalhada da arquitetura](docs/arquitetura.md)

**Atenção:** o desenho é um modelo conceitual, não uma implantação real. O Amazon DynamoDB, CloudWatch e IAM são serviços gerenciados representados fora da VPC. As setas indicam relações lógicas; permissões e rotas específicas são detalhadas na documentação.

## Serviços AWS e justificativas

| Categoria | Serviço | Função e justificativa |
|---|---|---|
| Redes | **Amazon VPC** | Rede isolada, com sub-redes públicas, de aplicação e de banco. |
| Computação | **Amazon EC2** | Backend e APIs da loja virtual; instâncias sem sessão persistida localmente. |
| Armazenamento | **Amazon S3** | Imagens, banners e comprovantes; conteúdo estático desvinculado das EC2. |
| Banco relacional | **Amazon RDS PostgreSQL Multi-AZ** | Clientes, catálogo, pedidos e estoque com transações ACID e failover. |
| Banco NoSQL | **Amazon DynamoDB** | Carrinhos e sessões com baixa latência e expiração por TTL. |
| Segurança | **AWS IAM** | Roles, políticas e credenciais temporárias para controle de acesso. |
| Monitoramento | **Amazon CloudWatch** | Métricas, logs e alarmes de infraestrutura e aplicação. |
| Balanceamento | **Application Load Balancer** | Distribui requisições HTTPS para as instâncias EC2 saudáveis. |
| Elasticidade | **EC2 Auto Scaling** | Ajusta automaticamente a quantidade de instâncias. |
| CDN | **Amazon CloudFront** | Cache e entrega de mídia e conteúdo estático armazenados no S3. |

Outros recursos da arquitetura: Internet Gateway, NAT Gateways, Security Groups, AWS Certificate Manager (ACM) e Amazon SNS.

## Fluxos de comunicação

1. **Navegação:** o cliente acessa arquivos estáticos pelo CloudFront, que obtém objetos do S3 privado por Origin Access Control (OAC). Requisições dinâmicas HTTPS chegam ao ALB e são encaminhadas à aplicação EC2, que consulta o RDS.
2. **Carrinho:** as EC2 consultam ou atualizam o DynamoDB, com autorização via IAM Role.
3. **Pedido:** após integração com gateway externo de pagamento, a aplicação grava pedido e atualiza o estoque em transação ACID no RDS. Um comprovante pode ser armazenado no S3. A emissão de nota fiscal oficial exigiria integração específica com emissor fiscal.
4. **Monitoramento:** o CloudWatch consolida métricas e logs e gera alarmes que podem acionar políticas de escalabilidade e notificações.

## Comparativo com Data Center local

Consulte [Comparativo técnico completo](docs/comparativo-tecnico.md). Em síntese, a nuvem oferece elasticidade e serviços gerenciados, mas **não é gratuita**: EC2, RDS, ALB e NAT Gateways podem gerar custos mesmo com pouca utilização. A alta disponibilidade reduz riscos, mas não garante ausência de indisponibilidades.

## Organização da equipe

| Integrante | Papel | Entregável |
|---|---|---|
| A definir | Arquiteto de Soluções | Diagrama e fluxos da arquitetura AWS. |
| A definir | Especialista em Rede e Computação | VPC, sub-redes, IGW, NAT, ALB, EC2 e Auto Scaling. |
| A definir | Especialista em Dados e Storage | S3, RDS, DynamoDB e CloudFront. |
| A definir | Especialista em Segurança e Observabilidade | IAM, Security Groups e CloudWatch. |
| A definir | Analista de Arquitetura Comparada | Data Center local versus AWS. |
| A definir | Líder de Documentação e Qualidade | README, Trello e revisão final. |

**Trello do projeto:** https://trello.com/b/zcC6SIO8/av2-cloud-solution-challenge-e-commerce-aws

## Arquivos

```text
av2-aws-ecommerce/
├── README.md
└── docs/
    ├── Projeto-AV2-Documentacao-Original.pdf
    ├── arquitetura.md
    ├── arquitetura-aws.png
    ├── arquitetura-aws.svg
    ├── arquitetura-aws.drawio
    ├── comparativo-tecnico.md
    └── equipe-e-entrega.md
```

## Referências

- [Documentação da AWS](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework – seis pilares](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Amazon EC2](https://docs.aws.amazon.com/ec2/)
- [Amazon S3](https://docs.aws.amazon.com/s3/)
- [Amazon RDS](https://docs.aws.amazon.com/rds/)
- [Amazon DynamoDB](https://docs.aws.amazon.com/dynamodb/)
- [Amazon CloudWatch](https://docs.aws.amazon.com/cloudwatch/)

---

**Estado:** proposta acadêmica documentada; sem uso prático de serviços AWS. Este material preserva o escopo do PDF da equipe, com ajustes técnicos de precisão.
