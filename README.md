# Portfólio Técnico — Estudo Azure (Infraestrutura, Governança e Observabilidade)

Portfólio prático documentando a implementação, validação e auditoria de ambientes no **Microsoft Azure** sobre a assinatura `Estudo_Azure` e o Resource Group `rgc_lab` (região `West US 2`), com foco em operações críticas, rastreabilidade de mudanças (ITIL/GMUD) e alinhamento à trilha **AZ-104**.

## Escopo e Topologia Base

- **Assinatura:** `Estudo_Azure`
- **Resource Group Principal:** `rgc_lab` (`West US 2`)
- **Redes Virtuais:** `vnet_hub` e `vnet_spoke` interligadas via **VNet Peering**
- **Máquinas Virtuais:**
  - `Ubunt-Server` (`10.10.1.4`, `Standard_B2ats_v2`)
  - `Windows-Server-2016` (`10.20.2.4`, `Standard_B2ats_v2`)
- **Controle de Custos (FinOps):** Desligamento programado (*Auto-shutdown*) nas VMs de laboratório.

---

## Laboratórios Concluídos

### Lab 1 — Rede Hub-and-Spoke, Hardening NSG e Network Watcher
- **Segmentação de Rede:** Topologia Hub-and-Spoke conectando `vnet_hub` e `vnet_spoke` com VNet Peering ativo.
- **Hardening Perimetral:**
  - Regra `Deny_RDP` na prioridade `100` do `Windows-Server-2016-nsg` bloqueando `TCP/3389` antes de regras genéricas de permissão.
  - Regra `Deny_ICMP` na prioridade `100` do `Ubunt-Server-nsg` bloqueando tráfego ICMP oriundo da Spoke (`10.20.2.4`).
- **Diagnóstico Determinístico:** Validação diretamente na pilha de rede do Azure via **Network Watcher** (`IP Flow Verify` e `NSG Diagnostics`), analisando avaliação em cadeia e correspondência dos cinco critérios (*5-tuple match*) sem depender apenas de testes na ponta.

### Lab 2 — Identidade (Entra ID), RBAC, Azure Policy e Resource Locks
- **Identidade Operacional:** Provisionamento da conta `Ayrton Senna da Silva` (`a.senna@...`) no **Microsoft Entra ID** para rastreabilidade individual nos logs.
- **Menor Privilégio (RBAC):** Atribuição da função `Reader` restrita ao escopo do `rgc_lab`, aplicando segregação de funções (*Segregation of Duties*).
- **Conformidade Contínua (Azure Policy):** Política nativa *Exigir uma marca nos recursos* exigindo a tag `Ambiente` em modo de imposição (*enforcement*), com exclusão controlada em `Estudo_Azure/rgc_lab` durante os testes.
- **Proteção Contra Exclusão (Resource Lock):** Lock `Trava_Producao` do tipo `Delete` (`CanNotDelete`) aplicado ao `rgc_lab` para impedir exclusões acidentais ou sem GMUD aprovada.

### Lab 3 — Observabilidade, Activity Log e Alertas no Azure Monitor
- **Métricas de Computação:** Monitoramento de `CPU Credits Consumed` na `Ubunt-Server` e de `Available Memory Bytes` na `Windows-Server-2016` no **Azure Monitor Metrics**.
- **Auditoria de Plano de Controle:** Consulta ao **Activity Log** do `rgc_lab` para correlacionar operações administrativas (`Add management lock`, `Create role assignment`) e eventos de VMs (`Start Virtual Machine`).
- **Alertas Proativos:** Configuração de regra de alerta de métrica sobre `CPU Credits Consumed` (limiar estático maior que `1`, avaliação a cada `1 minuto` e janela de `5 minutos`) no escopo das VMs do `rgc_lab`.

---

## Próximos Passos — Trilha AZ-104 (Labs 4 a 6)

- **Lab 4 (Storage):** Storage Account `LRS`, container privado, *Soft delete*, token SAS temporário e *Lifecycle Management* (transição para *Cool*).
- **Lab 5 (Compute & Load Balancing):** Azure Load Balancer *Standard*, *Backend Pool*, *Health Probe* e regra HTTP (`TCP/80`).
- **Lab 6 (Networking & Backup):** *Route Table* (UDR), *Private DNS Zone* com registro automático e *Recovery Services Vault*.

---

## Estrutura Sugerida do Repositório

```text
├── README.md
├── docs/
│   ├── Dossie_Estudo_Azure_Labs_1_2_3.pdf
│   └── Visao_Geral_3_Novos_Labs_AZ104.pdf
└── evidencias/
```

> **Nota de privacidade:** Antes de publicar o repositório como *Public*, revise capturas de tela e documentos para garantir que não haja credenciais, tokens, URLs SAS ativas ou informações pessoais/corporativas sensíveis.
