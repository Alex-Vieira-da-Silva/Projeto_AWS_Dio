# Relatório de Implementação de Serviços AWS

**Data:** 12/08/2025  
**Empresa:** Farmacêutica Metro  
**Responsável:** Alex Vieira  

---

## 📘 Introdução

Este relatório apresenta o processo de implementação de ferramentas na empresa **Farmacêutica Metro**, realizado por **Alex Vieira**.  
O objetivo do projeto foi elencar **3 serviços AWS** com a finalidade de **reduzir custos operacionais**, aumentar a escalabilidade da infraestrutura e preparar a empresa para a abertura de novas filiais com segurança e eficiência.

---

## ⚙️ Descrição do Projeto

O projeto foi dividido em **3 etapas**, cada uma com objetivos específicos:

### 🧩 Etapa 1 – Implantação do Amazon EC2

- **Objetivo:** Migrar o sistema de gestão farmacêutica (ERP) para a nuvem.
- **Ação:** Configuração de instâncias EC2 otimizadas para carga média, com sistema operacional Linux e banco de dados PostgreSQL.
- **Resultado:**  
  - Redução de custos com servidores físicos, manutenção e energia elétrica.  
  - Possibilidade de escalonamento automático conforme demanda.

---

### 🗄️ Etapa 2 – Armazenamento com Amazon S3

- **Objetivo:** Centralizar o armazenamento de documentos, receitas, prontuários e relatórios.
- **Ação:** Criação de buckets com políticas de acesso e criptografia ativada. Utilização de classes de armazenamento como S3 Standard e S3 Glacier.
- **Resultado:**  
  - Armazenamento seguro, escalável e com custo reduzido por GB.  
  - Eliminação de servidores de arquivos locais.

---

### 🔐 Etapa 3 – Conectividade com AWS Site-to-Site VPN

- **Objetivo:** Integrar as filiais à infraestrutura central na nuvem com segurança.
- **Ação:** Configuração de VPNs entre a VPC principal e as redes locais das filiais.
- **Resultado:**  
  - Comunicação segura entre unidades, sem necessidade de links dedicados caros.  
  - Facilidade na abertura de novas filiais com baixo custo de implantação.

---

## ✅ Conclusão

A implementação das ferramentas AWS na empresa **Farmacêutica Metro** trouxe os seguintes benefícios:

- 💸 Redução significativa de custos operacionais e de infraestrutura.  
- 📈 Maior escalabilidade e flexibilidade para expansão de filiais.  
- 🔐 Segurança aprimorada no armazenamento e transmissão de dados.  
- 🧠 Centralização dos sistemas e dados, facilitando a gestão e o suporte técnico.

Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

---

### 💰 Estimativas de Custo

| Serviço AWS     | Tipo de Uso         | Custo Mensal Estimado |
|-----------------|---------------------|-----------------------|
| Amazon EC2      | t3.medium (on-demand) | ~US$ 35             |
| Amazon S3       | 500 GB (Standard + Glacier) | ~US$ 6        |
| Site-to-Site VPN| 2 conexões ativas    | ~US$ 36              |

---

### 📐 Tabelas de Comparação

| Item                     | Infraestrutura Tradicional | Solução AWS         |
|--------------------------|----------------------------|---------------------|
| Custo Inicial            | Alto (servidores físicos)  | Baixo (on-demand)   |
| Escalabilidade           | Limitada                   | Automática          |
| Segurança de Dados       | Local e vulnerável         | Criptografia nativa |
| Tempo de Implantação     | Semanas                    | Horas               |
| Manutenção               | Manual e recorrente        | Automatizada        |

---

## 📎 Anexos

### 📊 Diagramas Arquiteturais

#### 1. Amazon EC2 – Migração do Sistema ERP para a Nuvem  
![Amazon EC2: ERP System Migration to Cloud](sandbox:/mnt/data/ec2_migration_diagram.png)

#### 2. Amazon S3 – Armazenamento Centralizado com Criptografia  
![Amazon S3: Centralized Storage with Encryption](sandbox:/mnt/data/s3_storage_diagram.png)

#### 3. AWS Site-to-Site VPN – Conectividade Segura entre Filiais  
![AWS Site-to-Site VPN: Secure Connectivity](sandbox:/mnt/data/vpn_connectivity_diagram.png)

---

**Assinatura do Gestor responsável pelo Projeto**  
Wex Company