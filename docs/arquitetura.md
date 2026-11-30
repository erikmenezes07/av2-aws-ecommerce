# Arquitetura AWS — detalhamento da proposta

## Região, VPC e rede

- Região de referência: **us-east-1**.
- Bloco da VPC: **10.0.0.0/16**.
- Duas Zonas de Disponibilidade, chamadas **AZ-a** e **AZ-b** apenas para representação.
- Sub-redes públicas: `10.0.1.0/24` e `10.0.2.0/24`, com ALB e NAT Gateways.
- Sub-redes privadas da aplicação: `10.0.11.0/24` e `10.0.12.0/24`, com EC2.
- Sub-redes privadas de dados: `10.0.21.0/24` e `10.0.22.0/24`, com RDS PostgreSQL Multi-AZ.
- Internet Gateway para entrada na camada pública; NAT Gateway por AZ para saídas de EC2 a destinos externos, conforme roteamento.

## Segurança

- **SG-ALB:** permite HTTPS TCP 443 de clientes.
- **SG-EC2:** recebe tráfego da aplicação somente do SG-ALB, na porta definida pelo backend.
- **SG-RDS:** permite TCP 5432 apenas do SG-EC2.
- **IAM Role associada ao EC2:** acesso restrito aos recursos necessários do S3 e DynamoDB, além de envio de logs ao CloudWatch quando configurado.
- **S3 Block Public Access:** ativado; CloudFront usa OAC para leitura dos arquivos estáticos. Arquivos privados de clientes devem ser entregues por mecanismo autorizado, como URLs pré-assinadas e verificações de permissão na aplicação.
- TLS no ALB com certificado do AWS Certificate Manager; criptografia em repouso em serviços de dados.

## Computação

- **Application Load Balancer** distribui requisições HTTPS entre targets EC2 saudáveis nas AZs.
- **EC2 Auto Scaling Group** mantém duas instâncias como base no projeto, distribuídas entre duas AZs, e escala conforme métricas e políticas. Os limiares propostos no PDF (70% para scale-out, 30% para scale-in) são uma hipótese de configuração, sujeita a ajustes por testes reais.
- Aplicação stateless: sessões no DynamoDB e arquivos no S3, sem depender do armazenamento local das EC2.

## Dados e armazenagem

- **RDS PostgreSQL Multi-AZ:** dados de clientes, produtos, estoque e pedidos; transações ACID e failover automático. O standby da configuração Multi-AZ tradicional não é uma réplica de leitura para consultas da aplicação.
- **DynamoDB On-Demand:** carrinhos de compras e sessões com TTL de 7 dias para expiração lógica. Exclusão por TTL ocorre de forma assíncrona e não necessariamente no instante exato.
- **S3:** imagens, banners, comprovantes e backups/arquivos necessários. Políticas Lifecycle podem mover objetos menos acessados para armazenamento mais econômico quando aplicável.
- **CloudFront:** distribui imagens e ativos estáticos do S3. As chamadas de API do modelo proposto seguem diretamente para o ALB; utilizar CloudFront diante do ALB seria uma extensão possível, não obrigatória.

## Fluxo lógico

1. Cliente solicita imagens e arquivos: **CloudFront → S3**.
2. Cliente utiliza API: **Cliente → IGW → ALB → EC2**.
3. EC2 consulta/grava **RDS** para catálogo, clientes e pedidos.
4. EC2 consulta/grava **DynamoDB** para carrinhos e sessões.
5. EC2 acessa provedor de pagamentos externo via rota de saída/NAT Gateway, se necessário.
6. **CloudWatch** recebe logs/métricas e gera alarmes; **IAM** controla acesso aos recursos.

## Cuidados de consistência

- DynamoDB, IAM e CloudWatch são serviços regionais/gerenciados e **não devem ser tratados como instâncias instaladas dentro das sub-redes da VPC**.
- O modelo tem alta disponibilidade em duas AZs, mas não constitui, por si só, plano completo de recuperação regional.
- Gerar nota fiscal válida exige integração fiscal específica; o escopo documenta armazenamento de comprovante PDF.
- O AWS Well-Architected Framework contempla **seis pilares**, incluindo Sustentabilidade.
