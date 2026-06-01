# Especificação Técnica: Arquitetura de Referência no Azure

Esta especificação descreve uma arquitetura escalável e resiliente no Microsoft Azure, projetada para atender aos requisitos do desafio "Construindo Arquiteturas no Azure" da DIO.

## Componentes da Arquitetura

### 1. Rede (Networking)
- **Virtual Network (VNet):** Isolamento lógico da infraestrutura.
- **Subnets:** Divisão da VNet em sub-redes pública (para balanceadores) e privada (para instâncias de computação e banco de dados).
- **Network Security Groups (NSG):** Regras de firewall para controlar o tráfego de entrada e saída.

### 2. Computação (Compute)
- **Virtual Machine Scale Sets (VMSS):** Permite o escalonamento automático de instâncias de máquinas virtuais com base na demanda.
- **Azure Load Balancer:** Distribui o tráfego de entrada entre as instâncias do VMSS para garantir alta disponibilidade.

### 3. Dados (Data Services)
- **Azure SQL Database:** Banco de dados relacional gerenciado (PaaS) para persistência de dados com alta disponibilidade integrada.

### 4. Monitoramento e Governança
- **Azure Monitor / Application Insights:** Monitoramento de performance e diagnóstico de erros.
- **Azure Resource Manager (ARM) / Bicep:** Utilização de Infraestrutura como Código para implantação consistente.

## Fluxo de Tráfego
1. O tráfego do usuário chega ao **Azure Load Balancer**.
2. O balanceador encaminha as requisições para as instâncias disponíveis no **VMSS**.
3. As aplicações nas instâncias processam as requisições e interagem com o **Azure SQL Database**.
4. Todo o ambiente é monitorado pelo **Azure Monitor**.
