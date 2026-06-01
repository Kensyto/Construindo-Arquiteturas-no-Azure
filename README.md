# Desafio de Projeto: Construindo Arquiteturas no Azure

Este repositório contém a entrega do desafio de projeto "Construindo Arquiteturas no Azure", parte do Bootcamp Microsoft Azure Essentials na DIO. O objetivo é desenhar e documentar uma arquitetura escalável e resiliente utilizando os serviços do Microsoft Azure.

## 📋 Descrição do Projeto

A arquitetura proposta foca em alta disponibilidade e escalabilidade, utilizando padrões modernos de infraestrutura em nuvem. O projeto inclui a segregação de redes, balanceamento de carga, escalonamento automático de computação e um banco de dados gerenciado.

## 🏗️ Arquitetura

Abaixo está a representação visual da arquitetura proposta:

```mermaid
graph TD
    User([Usuário]) --> LB[Azure Load Balancer]
    subgraph VNet [Virtual Network - 10.0.0.0/16]
        subgraph PublicSubnet [Sub-rede Pública - 10.0.1.0/24]
            LB
        end
        subgraph PrivateSubnet [Sub-rede Privada - 10.0.2.0/24]
            VMSS[VM Scale Set - App Nodes]
            DB[(Azure SQL Database)]
        end
    end
    LB --> VMSS
    VMSS --> DB
    Monitor[Azure Monitor / App Insights] -.-> VMSS
    Monitor -.-> DB
```

### Serviços Utilizados:

1.  **Azure Virtual Network (VNet):** Fornece o isolamento de rede e define o espaço de endereçamento IP.
2.  **Azure Load Balancer:** Garante a distribuição do tráfego de entrada para manter a aplicação disponível.
3.  **Virtual Machine Scale Sets (VMSS):** Permite que a aplicação escale horizontalmente de acordo com a carga de trabalho.
4.  **Azure SQL Database:** Serviço de banco de dados relacional PaaS, garantindo persistência de dados com redundância.
5.  **Azure Monitor:** Utilizado para coletar métricas e logs, garantindo a observabilidade do ambiente.

## 🚀 Passo a Passo para Execução

### Opção 1: Via Portal do Azure (Manual)
1.  **Criação do Grupo de Recursos:** Crie um novo Resource Group para organizar os recursos.
2.  **Configuração de Rede:** Crie a VNet e as sub-redes conforme a especificação técnica.
3.  **Provisionamento do Banco de Dados:** Configure o Azure SQL Server e o banco de dados.
4.  **Configuração do Balanceador:** Crie o Load Balancer e configure o IP público.
5.  **Implantação do VMSS:** Crie o Scale Set, associando-o à sub-rede privada e ao backend pool do Load Balancer.

### Opção 2: Via Infraestrutura como Código (Bicep)
Este repositório fornece um template Bicep para automação.
1.  Certifique-se de ter o [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli) instalado.
2.  Navegue até a pasta `iac/`.
3.  Execute o comando de implantação:
    ```bash
    az deployment group create --resource-group <nome-do-grupo> --template-file main.bicep
    ```

## 🔒 Segurança e Melhores Práticas
- **NSGs:** Foram planejadas regras restritivas nos Grupos de Segurança de Rede.
- **Isolamento:** O banco de dados e as VMs de aplicação estão em uma sub-rede privada, sem acesso direto pela internet.
- **Escalabilidade:** O uso de VMSS garante que o sistema possa lidar com picos de tráfego sem intervenção manual.

## 🔗 Links Úteis
- [Documentação do Azure](https://docs.microsoft.com/azure)
- [Bicep Documentation](https://learn.microsoft.com/azure/azure-resource-manager/bicep/)
- [DIO - Digital Innovation One](https://www.dio.me/)

---
Projeto desenvolvido como parte do aprendizado prático em Cloud Computing.
