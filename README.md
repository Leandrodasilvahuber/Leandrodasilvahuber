# Olá, eu sou o Leandro 👋

### Engenheiro de Software Sênior · Backend e Full Stack · Sistemas Distribuídos

> *"Funciona na minha máquina" não é estratégia de deploy. Saga com compensação automática é.* 😎

Há **15+ anos** transformando café ☕ em sistemas que aguentam o tranco. Trabalho com **Node.js, TypeScript, PHP/Laravel, Apache Kafka e AWS**, em microsserviços e arquitetura orientada a eventos.

Hoje processo com Kafka eventos de **todas as comarcas de Minas Gerais** ⚖️, e já fui referência técnica de uma plataforma que monitora **800 mil hectares de soja** 🌱. Se tem fila, retry, idempotência e um alarme às 3h da manhã envolvidos, provavelmente eu tô feliz.

### 👉 [**Site com todos os projetos**](https://www.leandrohuber.freeddns.org/) · [**Baixar CV**](https://www.leandrohuber.freeddns.org/assets/cv/Leandro_Huber_CV_Sistemas_Distribuidos_PT.pdf) · [**Certificados**](https://www.leandrohuber.freeddns.org/#certificados)

---

## 🏥 Projeto em destaque: Consultas · Farmácia & Clínica

Plataforma de saúde digital **orientada a eventos**: da consulta por telemedicina à receita, compra do medicamento, pagamento, nota fiscal e entrega. É uma demonstração, com dados fictícios.

**[Ver ao vivo](https://www.leandrohuber.freeddns.org/consultas/)** · **[Código](https://github.com/Leandrodasilvahuber/consultas)**

```
Consulta ─▶ Receita ─▶ Compra ─▶ Pagamento ─▶ Nota fiscal ─▶ Entrega
```

- ⚙️ **Microsserviços Node.js** que conversam por **EventBridge** e **SQS**, com **DLQ** por serviço
- 🧵 **Saga** com compensação: pagamento recusado devolve o estoque sozinho
- 📮 **Outbox**: estado e evento gravados na mesma transação do **DynamoDB**
- 💥 **Laboratório de caos** no ambiente local, para derrubar serviços e ver o sistema se recuperar
- 🐳 **Roda local** com Docker e LocalStack

> 💡 A demo liga sob demanda para não gastar à toa. Se aparecer a página de espera, é só aguardar um pouquinho.

---

## 🧪 Outros projetos no ar

| Projeto | O que é | Feito com |
|---|---|---|
| [**Observatório de Combustíveis**](https://www.leandrohuber.freeddns.org/gasolina) ([código](https://github.com/Leandrodasilvahuber/observatorio-combustiveis)) | Mapa de preços por estado com dados abertos da ANP, por menos de US$ 0,10/mês | Airflow, dbt, Terraform, Lambda |
| [**HüberClaude**](https://www.leandrohuber.freeddns.org/huberclaude) ([código](https://github.com/Leandrodasilvahuber/huberclaude)) | CLI de agente de código para Linux, dedicado ao OpenRouter (fork do OpenClaude) | TypeScript |
| [**Maya**](https://www.leandrohuber.freeddns.org/teacher) | Tutora de inglês com IA que corrige explicando em português | Go, React, Lambda, DynamoDB |
| [**Sigana**](https://www.leandrohuber.freeddns.org/sigana/) | Tarô de Marselha com leitura por IA em voz alta | Python, JavaScript, Lambda, DynamoDB |
| [**PobreFone**](https://www.pobrefone.xubi.org/) | O celular Android vira headset, webcam e alto-falante do PC | Python, WebRTC, React Native |
| [**HUNAMP**](https://www.leandrohuber.freeddns.org/hunamp/) | Rádio-relógio retrô com [51 rádios ao vivo](https://www.radios.xubi.org/), para Linux, Windows e Android | Python, Tkinter, S3 |
| [**Player de Frequências**](https://www.leandrohuber.freeddns.org/frequencias/) | 124 faixas sintetizadas ao vivo, sem nenhum arquivo de áudio | Web Audio API |

---

## 🎓 Treinamentos AWS

[![Badge AWS Cloud Quest: Cloud Practitioner](https://images.credly.com/size/110x110/images/30816e43-2550-4e1c-be22-3f03c5573bb9/blob)](https://www.credly.com/badges/b841cccb-366c-43e6-8597-6a94516c191c/public_url)

**AWS Cloud Quest: Cloud Practitioner** (badge de treinamento) · AWS Training & Certification · 12/2026 · **[Verificar no Credly](https://www.credly.com/badges/b841cccb-366c-43e6-8597-6a94516c191c/public_url)**

**Serverless - Knowledge Badge Readiness Path (includes Labs)** · AWS Training & Certification · 12/2026

Trilha de 8 treinamentos: Serverless Mindset, Lambda Foundations, Introduction to AWS Lambda (lab), Event-Driven Architectures, Scaling, API Gateway, Security and Observability e Deploying. **[Ver os certificados](https://www.leandrohuber.freeddns.org/#certificados)**

---

## 🛠️ Stack

| Área | Ferramentas |
|---|---|
| 🟢 **Backend** | Node.js, TypeScript, Express.js, PHP / Laravel, Java, Go, Python |
| 🕸️ **Sistemas distribuídos** | Kafka, RabbitMQ, EventBridge, SQS, SNS, Step Functions, Saga, Outbox, idempotência, DLQ |
| ☁️ **AWS e DevOps** | Lambda, API Gateway, DynamoDB, S3, CloudFront, Cognito, IAM, CloudWatch, X-Ray, SAM, Terraform, Docker, GitHub Actions |
| 🗄️ **Dados** | PostgreSQL, MySQL, MongoDB, DynamoDB, Redis, Elasticsearch, Airflow, dbt |
| 🎨 **Frontend** | Vue.js, React, React Native |
| 🤖 **IA** | LLMs, agentes, MCP, GitHub Copilot |

---

## 💼 Por onde andei recentemente

- **Desenvolvedor PHP / Laravel, Hammer Consult** *(2023 – atual)*
  Processamento assíncrono com **Kafka** de eventos de todas as comarcas de MG, busca em grandes volumes com **MongoDB** e **Elasticsearch**, cache com **Redis** e servidores **MCP** para o time.

- **Desenvolvedor Full Stack Sênior, DigiFarmz** *(2021 – 2023)*
  Referência técnica da arquitetura, microsserviços em **Laravel** e **Node.js**, tópicos Kafka entre serviços e pipelines de CI/CD que **reduziram os rollbacks em 30%** 🚀.

- **10+ anos antes disso** construindo backends e sistemas full stack em PHP, Node.js e Java. Sim, eu já vi coisas. 👀

---

## 📫 Bora conversar?

[![LinkedIn](https://img.shields.io/badge/LinkedIn-leandrohuberdev-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/leandrohuberdev/)
[![Email](https://img.shields.io/badge/Email-emaildohuber%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:emaildohuber@gmail.com)
[![YouTube](https://img.shields.io/badge/YouTube-leandrohubernews-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@leandrohubernews)

<sub>📍 Florianópolis (SC) · Disponível para PJ ou CLT · Eventualmente consistente, mas sempre disponível. 😉</sub>
