# 📒 Anotações – Overview no Microsoft Azure

## Criação da Conta
- Necessário criar conta gratuita no **Microsoft Azure** (30 dias com créditos e serviços gratuitos).
- Conta **Trial** pode ter restrições para alguns recursos ou regiões devido a custo ou disponibilidade.

## Portal do Azure
- O portal do Azure é o **mesmo para usuários gratuitos e empresas** (diferença apenas na disponibilidade de recursos).
- Possibilidade de personalização:
  - Idioma e região (ex.: Português, Inglês).
  - Aparência e tema (ex.: menu fixo, barra preta, tela cheia).
- Visualmente, não há limitações para contas gratuitas.

## Organização de Serviços no Portal
- Serviços divididos por categorias:
  - **Computação**: máquinas virtuais, área de trabalho virtual, SSH, discos, conjuntos de disponibilidade, etc.
  - **Redes**: Bastion (Jump Server), IPs, DNS, ExpressRoute, emparelhamento de rede (peering), load balancer.
  - **Armazenamento**: servidores, discos, migração de dados (estratégias para grandes volumes).
  - **Inteligência Artificial e Machine Learning**, **Banco de Dados**, **DevOps**, **Multinuvem**, entre outros.

## Conceitos Importantes
- **Bastion**: acesso seguro a máquinas na nuvem (funciona como um Jump Server).
- **Versão Prévia (Preview)**:
  - Recursos em teste, sem **SLA (Service Level Agreement)**.
  - Podem ser descontinuados sem aviso.
  - Risco em usar em **produção**.
- **SLA**: acordo de nível de serviço (garantia de disponibilidade).
- **Segurança na nuvem**: estar na nuvem **não significa estar seguro** — boas práticas são essenciais.

## Relevância da Nuvem
- A computação em nuvem já é **realidade em todas as áreas de TI**:
  - Desenvolvimento de software.
  - Inteligência Artificial.
  - Banco de dados.
  - Infraestrutura e suporte.
- A certificação **AZ-900** é introdutória, mas abre caminho para especializações.

---
---

# 📒 Anotações – Benefícios da Nuvem e SLA

## 🔹 Conceito de SLA (Service Level Agreement)
- Acordo de nível de serviço que define **tempo aceitável de inatividade**.
- Importante para entender a **disponibilidade** que será entregue por cada recurso.
- Não existe SLA de 100% → sempre haverá possibilidade de indisponibilidade.

## 🔹 Exemplos de SLA e indisponibilidade

| SLA (%)   | Indisponibilidade por Semana | Indisponibilidade por Mês | Indisponibilidade por Ano |
|-----------|-------------------------------|----------------------------|----------------------------|
| 99%       | ~1,68 horas                   | ~7,2 horas                 | ~3,65 dias                 |
| 99,9%     | ~10,1 minutos                 | ~43 minutos                | ~8,76 horas                |
| 99,99%    | ~1 minuto                     | ~4,3 minutos               | ~52 minutos                |
| 99,9999%  | ~0,01 minuto (6s)             | ~0,26 minutos              | ~31 segundos               |

📌 **Regra prática**: quanto mais *“noves”*, menor a indisponibilidade.

## 🔹 Responsabilidade da Microsoft
- Recursos **nativos** (ex.: Entra ID) → SLA garantido, com **ressarcimento** em caso de falha.
- Recursos **criados manualmente** (ex.: VMs sem redundância) → SLA depende da configuração feita e pode **não ter ressarcimento**.

## 🔹 Implicações para Arquitetos
- Sempre questionar **qual SLA é necessário** antes de desenhar a solução.
- SLA influencia:
  - Arquitetura.
  - Estrutura de comunicação.
  - Custos do projeto.
- Projetos de **teste** → podem usar SLA mais baixo (mais barato).
- Projetos **críticos** → precisam de SLA mais alto (mais recursos).

## 🔹 Estratégias de Disponibilidade no Azure
- **Zonas de disponibilidade** → VMs replicadas em zonas físicas diferentes.
- **Conjuntos de disponibilidade** → resiliência contra falhas e manutenções.
- Portal do Azure → fornece explicações e links para documentação.

## 🔹 Replicação de Armazenamento
- **LRS** (Locally Redundant Storage).  
- **ZRS** (Zone-Redundant Storage).  
- **GRS** (Geo-Redundant Storage).  
- **RA-GRS** (Read-Access Geo-Redundant Storage).  

📌 Quanto mais replicação → maior disponibilidade e resiliência, mas **maior custo**.

## 🔹 Considerações de Custo
- Alta disponibilidade impacta diretamente no **orçamento**.
- Projetos sem alinhamento de SLA e custo podem gerar insatisfação da gestão.
- Sempre alinhar: **qual o propósito do recurso? Produção, teste ou avaliação?**

## 🔹 Dica para Provas e Certificações
- Questões comuns: comparar SLAs diferentes.  
- **Regra simples**: *mais noves = menos tempo indisponível*.

---

👉 **Resumo**: Conhecer SLAs, opções de disponibilidade e replicação é essencial para projetar soluções na nuvem que equilibrem **custo, resiliência e necessidade do negócio**.

---
---

# 📒 Anotações – Tipos de Serviço de Nuvem

## 🔹 Modelos de Serviço de Nuvem
- **IaaS (Infraestrutura como Serviço)** → mais responsabilidade do cliente (manutenção, ajustes, configurações).  
- **PaaS (Plataforma como Serviço)** → equilíbrio de responsabilidades.  
- **SaaS (Software como Serviço)** → menos responsabilidade do cliente, maior simplicidade.

---

## 🔹 Criação de Máquina Virtual (VM)
- **Escolha da imagem** (ex.: Windows Server 2019).  
- **Modelo de cobrança**: *Pay-as-you-go*.  
- **Responsabilidade do cliente**:
  - Configuração de discos adicionais.
  - Rede (endereçamento, exposição à internet).
  - Gerenciamento (proteção, desligamento automático).
  - Backup e políticas de segurança.
- **Observação**: criar VM não é apenas “colocar nome e usuário” → várias opções precisam ser configuradas.  
- **Dica**: explorar o portal antes de ir direto para código → ajuda a compreender melhor cenários reais.

---

## 🔹 Criação de Banco de Dados SQL
- Configurações iniciais:
  - **Assinatura**.
  - **Grupo de recursos**.
  - **Nome do banco de dados**.
  - **Servidor lógico** (nome, localização, método de autenticação).
- Configuração de **redundância** → relacionado ao **SLA**.
- O portal já exibe **previsão de custo mensal** com base nas escolhas feitas.

---

## 🔹 Estimativas de Custos
- **Calculadora do Azure**:
  - Permite simular uso de recursos.
  - Gera previsão detalhada de custos.
  - Exporta para **Excel** → útil para apresentar a clientes.
- Importante para alinhar **necessidades do projeto** com **orçamento disponível**.

---

## 🔹 Relação SLA x Modelo de Serviço
- Quanto mais você gerencia → **menor o SLA garantido pela Microsoft**.
- **IaaS** → mais esforço do cliente, mais controle.  
- **PaaS** → equilíbrio entre responsabilidades.  
- **SaaS** → menos esforço, mais simplicidade, maior cobertura da Microsoft.  

---

👉 **Resumo**:  
- VM e Banco de Dados no Azure trazem muitas opções de configuração → responsabilidade varia conforme o modelo de serviço (IaaS, PaaS, SaaS).  
- Custos e SLA estão diretamente ligados às escolhas de configuração.  
- Antes de criar recursos em produção → alinhar responsabilidade, disponibilidade e orçamento.
