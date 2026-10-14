<div align="center">

# 🚘 AutoInsight AI

### Inteligência automotiva orientada por dados

**Consulta de preços FIPE, análise histórica e estimativas com Machine Learning em uma aplicação web.**

[🌐 Acessar aplicação](https://fipe-insight.lovable.app) · [📖 Documentação da API](https://autoinsight-ai-qd29.onrender.com/docs) · [🩺 Status da API](https://autoinsight-ai-qd29.onrender.com/health)

![Status](https://img.shields.io/badge/status-MVP%20v1.0-2563eb) ![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white) ![Machine Learning](https://img.shields.io/badge/ML-HistGradientBoosting-0f172a)

</div>

---

## 📌 Visão geral

O **AutoInsight AI** é uma aplicação de Ciência de Dados desenvolvida para explorar o mercado brasileiro de veículos a partir de registros históricos da **Tabela FIPE**. A plataforma permite selecionar um automóvel, consultar seu preço de referência, visualizar a evolução mensal e obter uma **estimativa produzida por um modelo de Machine Learning**.

O projeto integra tratamento de dados, treinamento de modelo, construção de API, automação entre serviços, interface web e geração de relatórios — demonstrando um fluxo de ponta a ponta de um produto de dados.

> **Importante:** a estimativa do modelo não é uma cotação oficial FIPE nem uma garantia de preço futuro. O serviço de previsão atual não especifica um horizonte temporal; por isso, os resultados não devem ser apresentados como previsões para um mês ou ano determinado.

## 🖥️ Demonstração da plataforma

### Análise individual

![Análise do veículo e indicadores FIPE](assets/analise-veiculo.png)

### Evolução histórica FIPE

![Gráfico da evolução histórica FIPE](assets/evolucao-fipe.png)

### Histórico de consultas

![Histórico de consultas salvo no navegador](assets/historico-consultas.png)

### Recuperação de análise salva

![Visualização de uma análise recuperada](assets/analise-salva.png)

## ✨ Funcionalidades da v1.0

- **Catálogo FIPE:** seleção dependente de marca, modelo e ano-modelo.
- **Preço de referência:** exibição do preço FIPE e respectiva data de referência.
- **Estimativa com IA:** preço estimado, variação percentual e tendência retornados pelo modelo.
- **Evolução histórica:** gráfico mensal com filtros de 6, 12, 24 meses ou período completo.
- **Histórico local:** armazenamento e recuperação de consultas reais no navegador (`localStorage`).
- **Relatórios em PDF:** exportação da análise com indicadores, gráfico e observações metodológicas.
- **Modo demonstração:** exploração da interface, separado do modo com dados reais.
- **Interface responsiva:** experiência visual em tema escuro, com identidade própria.

## 🏗️ Arquitetura da solução

```mermaid
flowchart LR
    U[Usuário / navegador] --> L[Lovable · Interface web]
    L --> B[Lovable Cloud · Funções de backend]
    B -->|Requisição autenticada| N[n8n · Webhook de previsão]
    N -->|POST /predict| A[FastAPI · Render]
    A --> M[Modelo ML + base FIPE]
    M --> A
    A --> N
    N --> B
    B --> L
    L --> H[(localStorage · histórico)]
    L --> P[Exportação PDF]
    B -->|Catálogo e histórico FIPE| A
```

**Fluxo da previsão:** o visitante seleciona o veículo no Lovable; uma função de backend envia a solicitação autenticada ao n8n; o workflow encaminha os parâmetros à API FastAPI no Render; a API executa a inferência e devolve os resultados à interface.

**Segurança:** credenciais e chaves de integração devem permanecer no backend/gerenciador de segredos, nunca no código público do frontend ou neste repositório.

## 🧰 Tecnologias

| Camada | Tecnologia | Responsabilidade |
|---|---|---|
| Dados e modelagem | Python, bibliotecas de análise de dados, scikit-learn | Preparação dos dados e treinamento do modelo |
| Machine Learning | `HistGradientBoostingRegressor` | Estimativa baseada em padrões históricos |
| API | FastAPI | Catálogo FIPE, histórico e inferência |
| Hospedagem da API | Render | Execução do backend Python |
| Orquestração | n8n | Webhook autenticado e encaminhamento da previsão |
| Frontend | Lovable | Interface e interação com o usuário |
| Backend da interface | Lovable Cloud | Chamadas seguras aos serviços |
| Histórico local | `localStorage` | Persistência de análises no navegador |
| Relatórios | PDF | Exportação de análises |
| Versionamento | Git / GitHub | Organização e publicação do projeto |

## 🧠 Modelo de Machine Learning

O projeto utiliza um modelo de **Gradient Boosting para regressão**, treinado a partir de uma base histórica de preços FIPE.

### Indicadores informados durante o desenvolvimento

| Indicador | Valor aproximado |
|---|---:|
| Registros utilizados no treinamento | **5,58 milhões** |
| Variáveis de entrada do modelo | **11** |
| MAPE (erro percentual absoluto médio) | **1,07%** |
| Registros disponíveis no catálogo/base de consulta | **679.756** |

Esses números refletem os resultados relatados durante o desenvolvimento. Para avaliação técnica ou reprodutibilidade, é recomendável documentar o procedimento de separação entre treino e teste, a versão da base e o cálculo das métricas no código de treinamento.

**Interpretação do MAPE:** uma média de erro percentual de aproximadamente 1,07% no conjunto avaliado **não significa** que toda previsão individual terá esse erro nem demonstra, isoladamente, capacidade de antecipar preços futuros. Em dados temporais, a estratégia de validação e o risco de vazamento de informação são especialmente relevantes.

## 🔌 API e endpoints

Base URL: `https://autoinsight-ai-qd29.onrender.com`

| Método | Endpoint | Finalidade |
|---|---|---|
| `GET` | `/health` | Estado da API e do modelo |
| `GET` | `/marcas` | Lista de marcas |
| `GET` | `/modelos?marca=Fiat` | Modelos de uma marca |
| `GET` | `/anos?codigo_fipe=001494-0` | Anos disponíveis |
| `GET` | `/historico?codigo_fipe=001494-0&ano_modelo=2025` | Série histórica FIPE |
| `POST` | `/predict` | Estimativa do modelo de ML |

Exemplo de requisição **direta à API**, útil para testes técnicos:

```bash
curl -X POST "https://autoinsight-ai-qd29.onrender.com/predict" \
  -H "Content-Type: application/json" \
  -d '{"codigo_fipe":"001494-0","ano_modelo":2025}'
```

> Na aplicação web, a chamada de previsão é intermediada pelo backend seguro e pelo n8n. O exemplo acima não contém nem revela a chave privada do webhook.

O serviço pode levar mais tempo na primeira chamada quando a hospedagem estiver em repouso.

## 📊 Exemplo de análise

Em uma consulta realizada para **Fiat ARGO DRIVE 1.0 6V Flex, ano-modelo 2025, código FIPE 001494-0**, com referência de outubro de 2026, a aplicação apresentou:

| Indicador | Resultado da consulta |
|---|---:|
| Preço FIPE de referência | R$ 70.311,00 |
| Estimativa do modelo | R$ 70.033,75 |
| Variação estimada | -0,39% |
| Tendência informada | Estável |
| Variação histórica em 24 meses | -11,92% |

*Exemplo histórico para demonstração do funcionamento; os valores podem variar conforme a referência FIPE e a atualização da base.*

## 💾 Histórico e privacidade

O histórico da v1.0 é salvo **localmente no navegador**. Ele não é sincronizado entre dispositivos e pode ser apagado se o usuário limpar os dados do site. As consultas recuperadas representam o resultado registrado no momento original, não uma atualização automática de preços.

## ⚠️ Limitações e boas práticas

- A previsão estatística **não é recomendação de compra, venda ou investimento**.
- **Horizonte temporal não especificado:** não associar a estimativa a um prazo sem atualização metodológica do modelo/API.
- O histórico depende dos meses disponíveis para cada código FIPE e ano-modelo.
- Serviços em hospedagem gratuita podem apresentar demora inicial ou indisponibilidade temporária.
- O MAPE deve ser interpretado em conjunto com a metodologia de avaliação do modelo.
- As informações FIPE são valores de referência; preços de negociação podem diferir.

## 🚀 Acesso e execução

**Aplicação web:** https://fipe-insight.lovable.app

**Documentação interativa da API:** https://autoinsight-ai-qd29.onrender.com/docs

**Repositório:** https://github.com/CleberLopes2022/AutoInsight-AI

Para reproduzir o ambiente localmente, consulte os arquivos e as dependências efetivamente presentes no repositório. A configuração de segredos do n8n e do Lovable Cloud é privada e não deve ser publicada. O frontend e o workflow podem depender de configurações gerenciadas nas respectivas plataformas.

## 🗺️ Possíveis evoluções

- Comparação entre veículos.
- Sincronização do histórico entre dispositivos, mediante autenticação.
- Avaliação temporal mais detalhada e definição explícita do horizonte preditivo.
- Monitoramento de qualidade dos dados e desempenho do modelo.

Essas funcionalidades **não fazem parte do escopo concluído da v1.0**.

## 👨‍💻 Sobre o projeto

Projeto de portfólio de **Ciência de Dados e Engenharia de Aplicações de IA**, com foco em disponibilizar análises compreensíveis ao usuário final por meio de uma solução integrada.

---

<div align="center">

**AutoInsight AI · Dados que movem decisões**

[🌐 Experimentar](https://fipe-insight.lovable.app)

</div>
