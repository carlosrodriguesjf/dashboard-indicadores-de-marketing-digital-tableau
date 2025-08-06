
# 📊 Dashboard de Indicadores de Marketing Digital (E-commerce)

## 👤 Autor e Contato
- **Nome**: Carlos Rodrigues  
- **E-mail**: carlos.rodrigues@gmail.com  
- **LinkedIn**: [linkedin.com/in/carlos-rodrigues](https://linkedin.com/in/carlos-rodrigues)  
- **GitHub**: [github.com/carlos-rodrigues](https://github.com/carlos-rodrigues)

---

## 🧠 Contexto e História do Projeto

A **DataBotics AI Solutions**, empresa fictícia de soluções em dados e automação, foi contratada por um grande e-commerce nacional que enfrentava desafios para entender a real performance de suas campanhas de marketing digital. Com operações em diferentes regiões do Brasil e múltiplos canais de tráfego, a empresa precisava de uma solução clara e eficaz para tomar decisões estratégicas baseadas em dados.

O time de análise de dados da DataBotics recebeu a missão de desenvolver um **dashboard interativo no Tableau**, com foco em:

- Monitoramento em tempo real de campanhas digitais
- Otimização dos investimentos em mídia
- Identificação rápida de gargalos no funil de conversão
- Análise por canal, público, dispositivo e região

Para isso, foi construído um dataset sintético, mas realista, contemplando as principais dimensões e métricas utilizadas no marketing digital. O projeto simula uma entrega profissional de uma consultoria de BI com foco em performance digital.

---

## 📌 Descrição

Este projeto tem como objetivo simular a análise de desempenho de campanhas de marketing digital para e-commerce, utilizando um dashboard interativo desenvolvido no **Tableau**. Os dados foram gerados de forma **sintética e realista**, representando diferentes dimensões relevantes para avaliação estratégica de campanhas online. A análise foi desenvolvida no contexto da empresa fictícia **DataBotics AI Solutions**.

---

## 🔍 Considerações Iniciais

- Os dados utilizados neste projeto são **sintéticos** e foram criados apenas para fins **educacionais e demonstrativos**.
- O projeto simula um ambiente real de **inteligência de marketing digital**, considerando variáveis de segmentação e desempenho.
- Não abrange ações offline ou vendas físicas — o foco está **exclusivamente no ambiente digital**.

---

## 🎯 Objetivos

- Construir um **dashboard interativo** no Tableau com os principais KPIs de marketing digital.
- Fornecer uma visão executiva para análise de performance por **segmento, canal, dispositivo e perfil demográfico**.
- Simular o trabalho de um **analista de BI/marketing** em ambiente corporativo.
- Demonstrar competências em **visual analytics, criação de KPIs estratégicos e storytelling com dados**.

---

## 🧾 Variáveis do Dataset

As principais variáveis utilizadas na análise são:

- **Localização**:
  - Região
  - Estado
  - Cidade

- **Campanha**:
  - Tipo de campanha (Awareness, Conversão, Retargeting etc.)
  - Segmento do produto ou serviço
  - Fonte de tráfego (Pago, Orgânico, Social, Direto etc.)
  - Dispositivo (Desktop, Mobile, Tablet)

- **Perfil do Público**:
  - Gênero
  - Faixa etária

- **Métricas de Performance**:
  - Impressões
  - Cliques
  - Leads
  - Conversões

- **Indicadores Financeiros e de Eficiência**:
  - CPC (Custo por Clique)
  - CPL (Custo por Lead)
  - CPA (Custo por Aquisição)
  - CTR (Taxa de Cliques)

- **Comportamento do Usuário**:
  - Tempo médio no site
  - Taxa de rejeição (Bounce rate)
  - Visualizações de página

---

# 📘 Dicionário de Dados – Projeto: Dashboard de Indicadores de Marketing Digital

| **Nome da Coluna**      | **Tipo de Dado**      | **Descrição**                                                                 |
|--------------------------|------------------------|--------------------------------------------------------------------------------|
| `data`                   | Data                   | Data em que os dados foram registrados (formato: AAAA-MM-DD).                 |
| `campanha`               | Texto (categoria)      | Nome da campanha de marketing veiculada.                                      |
| `segmento`               | Texto (categoria)      | Segmento do mercado-alvo (ex: Moda, Tecnologia, Alimentos, etc).              |
| `cidade`                 | Texto (categoria)      | Cidade em que a campanha foi executada ou os dados foram coletados.           |
| `dispositivo`            | Texto (categoria)      | Tipo de dispositivo usado pelo usuário (Desktop, Mobile, Tablet).             |
| `fonte_trafego`          | Texto (categoria)      | Origem do tráfego (ex: Google, Facebook, Instagram, Tráfego Direto, etc).     |
| `impressões`             | Inteiro                | Quantidade de vezes que o anúncio foi exibido.                                |
| `cliques`                | Inteiro                | Quantidade de vezes que os anúncios foram clicados.                           |
| `conversões`             | Inteiro                | Quantidade de conversões (ex: vendas ou ações desejadas).                     |
| `leads`                  | Inteiro                | Quantidade de leads gerados (cadastros ou contatos).                          |
| `custo`                  | Decimal (R$)           | Valor gasto com a campanha nesse registro.                                    |
| `tempo_medio_sessao`     | Decimal (minutos)      | Tempo médio que os usuários passaram no site após clicar no anúncio.          |
| `taxa_rejeicao`          | Percentual (0 a 100)   | Porcentagem de usuários que saíram da página sem interação relevante.         |
| `CTR`                    | Percentual (0 a 100)   | Click Through Rate: cliques ÷ impressões × 100.                               |
| `CPC`                    | Decimal (R$)           | Custo por Clique: custo ÷ cliques.                                            |
| `CPA`                    | Decimal (R$)           | Custo por Aquisição: custo ÷ conversões.                                      |
| `CPL`                    | Decimal (R$)           | Custo por Lead: custo ÷ leads.                                                |
| `taxa_conversao`         | Percentual (0 a 100)   | Taxa de conversão: conversões ÷ cliques × 100.                                |



---

## 📊 Ferramenta Utilizada

- **Tableau Public** (para visualização e publicação do dashboard)

---

## 📁 Estrutura do Projeto

```
📦 dashboard-marketing-digital/
├── README.md
├── dados/
│   └── dataset_marketing_sintetico.csv
├── imagens/
│   └── preview_dashboard.png
├── tableau/
│   └── dashboard_marketing.twbx
```

---

## 📸 Captura de Tela do Dashboard

![Dashboard Preview](imagens/preview_dashboard.png)

---

## ✅ Principais Entregas

- Dataset sintético com múltiplas dimensões de análise
- Dashboard completo com filtros interativos e KPIs
- Insights estratégicos de performance digital por canal e público
- Relatório explicativo com sugestões de otimização

---

## 📈 Habilidades Demonstradas

- Visual Analytics com Tableau
- Construção de KPIs estratégicos para marketing digital
- Modelagem de dados sintéticos
- Storytelling com dados
- Simulação de cenário real corporativo

---

## 🚀 Próximos Passos

- Incluir novas métricas como ROI e Lifetime Value
- Simular integrações com dados de CRM ou vendas
- Expandir a análise para outros canais (ex: marketplaces)

---

## 📞 Contato

Caso deseje trocar ideias sobre o projeto ou colaborar em iniciativas semelhantes, fique à vontade para entrar em contato!
