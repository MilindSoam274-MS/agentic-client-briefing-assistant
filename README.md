# 🚀 Agentic AI — Client Briefing Assistant

> AI-powered system that reduces sales preparation time from **2–3 hours to <5 minutes** using Generative + Agentic AI

---

## 🧠 Problem Statement

Sales representatives in B2B organizations spend **2–3 hours daily** researching clients before meetings. This leads to:

* ❌ Inconsistent preparation quality
* ❌ Reduced time for actual selling
* ❌ Missed insights and opportunities
* ❌ No measurable ROI on preparation effort

---

## 💡 Solution

An **Agentic AI-powered Client Briefing Assistant** that:

* Aggregates data from CRM + external sources
* Uses Generative AI to summarize insights
* Uses Agentic AI to orchestrate workflows
* Generates **meeting-ready briefing reports in under 5 minutes**

---

## ⚡ Key Impact

* ⏱️ **70%+ reduction in prep time**
* 📈 **25% increase in sales productivity**
* 💡 Improved consistency across meetings
* 📊 Measurable ROI for sales enablement

---

## 🔗 Quick Access

* 📄 PRD → `/docs/PRD.pdf`
* 🎨 UI Prototype → `/prototypes/high_fidelity.html`
* ⚙️ Workflow → `/workflows/n8n_workflow.json`

---

## 🔄 System Workflow

```text
Trigger → Identify Client → Fetch Data → Validate → Summarize → Generate Briefing
```

---

## 🧠 System Architecture

```mermaid
flowchart LR

A[User / Calendar Trigger] --> B[Agent Controller]

B --> C[Client Identification]
B --> D[Data Fetch Layer]

D --> E1[CRM Data]
D --> E2[News APIs]
D --> E3[Social Media]
D --> E4[Financial Data]

E1 --> F[Agentic Validation Layer]
E2 --> F
E3 --> F
E4 --> F

F --> G[GenAI Processing]

G --> H1[Summarization]
G --> H2[Entity Extraction]
G --> H3[Insight Generation]

H1 --> I[Briefing Generator]
H2 --> I
H3 --> I

I --> J[Output: Meeting Briefing]

J --> K[CRM Dashboard Display]
```

---

## 🤖 Why Agentic AI (Not Just GenAI)

### Generative AI

* Summarizes large amounts of data
* Extracts insights from unstructured inputs

### Agentic AI

* Decides **what data to fetch**
* Validates **relevance and freshness**
* Handles **end-to-end workflow orchestration**

---

### 🧩 Key Differentiator

This is NOT just an LLM-based tool.

It is a **multi-step autonomous pipeline** that:

* Fetches → Validates → Processes → Generates → Delivers insights

---

## 🛠️ Tech Stack

* 🧠 LLMs (OpenAI / GPT-based models)
* 🔗 Agentic workflows (n8n)
* 📊 CRM integrations (Salesforce / HubSpot)
* 🌐 External APIs (news, financial data)
* 🧩 Data processing & orchestration

---

## ⚙️ Engineering & AI Design

### 🔄 Workflow Engine

* n8n-based orchestration
* Multi-step execution pipeline

### 🧠 AI Layers

* **GenAI Layer** → Summarization & insights
* **Agentic Layer** → Decision-making & validation

### 📡 Data Sources

* CRM systems
* News APIs
* Social & financial data

### 🔐 Reliability

* Fallback to cached data
* Missing data detection
* Human-in-loop validation

---

## 🧪 Prototypes

Multi-fidelity UI design:

* Low Fidelity → `/prototypes/low_fidelity.html`
* Mid Fidelity → `/prototypes/mid_fidelity.html`
* High Fidelity → `/prototypes/high_fidelity.html`

---

## 🎬 Demo — User Flow

1. Sales rep opens CRM
2. Selects a client
3. Clicks **"Generate Briefing"**
4. AI processes multi-source data
5. Receives **meeting-ready briefing in <5 minutes**

---

### ⚡ Transformation

```text
Before: 2–3 hours manual research  
After:  <5 minutes AI-generated briefing  
```

---

## 📊 Product Thinking & Strategy

### 🎯 Problem Validation

* High-frequency daily pain point
* Significant time loss (2–3 hrs/day)

---

### 📈 Success Metrics

* Prep time reduced to <15 minutes
* ≥80% adoption within 90 days
* ≥25% productivity uplift

---

### 💰 Business Model

* B2B SaaS
* ₹2,500–₹4,000 per user/month
* Value driven by time savings + productivity

---

### ⚖️ Prioritization (RICE Framework)

* Security & Compliance → Highest priority
* Automated Briefings → Core feature
* CRM Integration → Critical dependency

---

## 🔐 AI Governance & Safety

* Uses only CRM + public data
* No autonomous decision-making
* Human-in-the-loop validation
* No direct client interaction

---

## 🚀 Future Enhancements

* Real-time meeting copilot
* Predictive deal insights
* Voice-enabled assistant
* Advanced analytics dashboard

---

## 📂 Project Structure

```
docs/ → PRD & business case  
prototypes/ → UI wireframes  
workflows/ → automation logic  
data/ → sample dataset  
assets/ → images & demo  
```

---

## ⭐ Why This Project Matters

This project demonstrates:

* Product thinking (PRD → metrics → GTM)
* AI system design (GenAI + Agentic AI)
* Workflow automation (n8n)
* UX design (multi-fidelity prototypes)
* End-to-end ownership

---

## 👤 Author

**Milind Soam**
AI Engineer | Product Thinker | Agentic Systems Builder

---

## 🚀 About the Program

Built as part of:

**BITSOM x Masai — Product Management with Generative & Agentic AI**

---

## ⭐ If you find this interesting

Feel free to ⭐ the repo and connect!
