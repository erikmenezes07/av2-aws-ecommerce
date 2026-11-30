# Comparativo Técnico — Data Center Local x Nuvem AWS

| Critério | Data Center Local (On-Premises) | Arquitetura Proposta na AWS |
|---|---|---|
| **Custos** | Alto investimento inicial (CAPEX) em servidores, rede, energia e refrigeração; operação e manutenção recorrentes. | Custos operacionais (OPEX) por recursos e consumo. Alguns serviços geram cobrança contínua mesmo com tráfego baixo (RDS, EC2, NAT, ALB). |
| **Escalabilidade** | Expansão depende de aquisição, instalação e configuração de equipamentos. | EC2 Auto Scaling aumenta e reduz instâncias conforme métricas; S3 e DynamoDB são gerenciados e elásticos. |
| **Disponibilidade** | Redundância exige infraestrutura local duplicada, energia e links alternativos e, se necessário, segundo site. | Múltiplas AZs, ALB e RDS Multi-AZ reduzem pontos únicos de falha; não eliminam todos os riscos. |
| **Segurança** | Controle e responsabilidade sobre infraestrutura física, hardware, rede, SO e aplicativos. | Responsabilidade compartilhada: AWS protege a infraestrutura da nuvem; o cliente gerencia identidade, permissões, SO de EC2, dados e aplicação. |
| **Operação** | Manutenção de servidores, substituição de peças, atualização de sistemas e rotinas de backup. | RDS e S3 simplificam operações gerenciadas, mas EC2 e o aplicativo ainda exigem atualizações e acompanhamento. |
| **Recuperação** | Backups e locais alternativos devem ser projetados e mantidos internamente. | Snapshots/backups, PITR do RDS, versionamento S3 (quando habilitado) e reprovisionamento por AMIs. RTO/RPO precisam ser planejados e testados. |

## Conclusão

Para um e-commerce com picos sazonais, a AWS permite ajustar a capacidade da aplicação sem comprar equipamentos antecipadamente. O modelo proposto adiciona disponibilidade Multi-AZ, armazenamento independente da computação e monitoramento centralizado. A escolha econômica definitiva dependeria de estimativas de tráfego, banco, armazenamento, rede e comparação de custo total de propriedade. Este projeto não realizou provisionamento, benchmarks ou orçamento real.
