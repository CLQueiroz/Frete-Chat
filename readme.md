# 📦 Cálculo Inteligente de Frete via Chat com IA

## 🧠 Visão Geral

Esta aplicação tem como objetivo simplificar e automatizar o processo de **cotação de frete**, permitindo que usuários finais realizem cotações diretamente por meio de uma interface de **chat com inteligência artificial**. Através de perguntas simples, o cliente pode simular entregas, consultar transportadoras cadastradas e visualizar preços em tempo real.

---

## 🎯 Objetivo da Aplicação

- Permitir cotações de frete de forma natural e conversacional
- Reduzir tempo de resposta e esforço manual no processo logístico
- Exibir transportadoras e preços com base nos dados da entrega
- Aumentar a autonomia do cliente no momento da contratação

---

## 💬 Exemplo de Uso

```plaintext
Usuário: Preciso fazer uma entrega de São Paulo para Belo Horizonte.

IA: Qual o tipo da carga? Pode me informar peso e dimensões?

Usuário: É um pallet de 100kg com 1 metro cúbico.

IA: 
✅ Transportadora A – R$350 – Entrega em 2 dias úteis  
✅ Transportadora B – R$420 – Entrega em 1 dia útil  
✅ Transportadora C – R$280 – Entrega em 3 dias úteis

Deseja gerar uma proposta ou selecionar uma opção?
```

---

## 🛠️ Funcionalidades

- **Interface de Chat com IA**: comunicação por linguagem natural
- **Consulta de Transportadoras**: por origem, destino e tipo de carga
- **Cálculo de Frete**: com base em regras e tabelas personalizadas
- **Relatório de Proposta**: geração de documento com resumo da cotação
- **Painel Admin** (opcional): gestão de transportadoras, regras e preços

---

## ⚙️ Tecnologias Utilizadas

### Backend (C#)

- ASP.NET Core Web API
- Entity Framework Core
- Banco de dados: PostgreSQL ou SQL Server
- API RESTful para integração frontend/backend
- Módulo de cálculo com regras configuráveis

### IA e Processamento de Linguagem Natural

- OpenAI GPT-4o via API
- Alternativas: Azure OpenAI, Claude, Mistral
- Filtros de segurança e correção de dados do usuário

### Frontend

- React com componente de chat (ex: react-chat-ui)
- Estilo responsivo para desktop e mobile
- Opção de embutir em sistemas existentes

---

## 🧩 Expansões Futuras

- Integração com WhatsApp / Telegram
- Geração automática de pedidos após cotação
- Histórico de cotações e comparativos por cliente
- Recomendação da melhor transportadora com base em KPIs

---

## 📊 Benefícios Esperados

- Aumento da velocidade no processo de cotação
- Redução de erros humanos
- Atendimento 24h com assistente inteligente
- Escalabilidade para múltiplos clientes e demandas simultâneas

---

## 📂 Estrutura do Projeto (sugestiva)

```
/src
  /Controllers       # Endpoints da API em C#
  /Services          # Lógica de negócio (cálculo de frete, IA, etc)
  /Models            # Entidades: Transportadora, Cotação, Cliente
  /Data              # DbContext e migrações
  /Frontend          # Projeto React do frontend de chat
/docs                # Documentação técnica e exemplos de uso
```

---

## 🚀 Como Apresentar

- Demonstre o fluxo de uso em tempo real
- Mostre exemplos reais de transportadoras cadastradas
- Simule uma cotação com valores fictícios
- Destaque como o cliente pode obter resposta em segundos, sem precisar preencher formulários

---

## 📎 Contato para Mais Informações

**Responsável pelo Projeto**: Caique Onisto Queiroz  
**Tecnologia Base**: IA com OpenAI + C# ASP.NET Core + React  
**Status**: Em fase de planejamento/prototipação

---
