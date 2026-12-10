# 🧪 Portfólio QA - Sistema de Oficina Autoelétrica

Projeto prático desenvolvido para aplicar os fundamentos de **Garantia e Controle de Qualidade de Software (QA/QC)** baseados no syllabus **ISTQB CTFL**, simulando o ciclo de vida real de uma funcionalidade.

---

## 📋 1. História de Usuário (RF-01 a RF-04)

**Como** atendente/recepcionista da oficina autoelétrica,  
**Quero** cadastrar os dados básicos do cliente (Pessoa Física) e do veículo para gerar orçamentos rápidos, exigindo os dados fiscais apenas na aprovação do serviço,  
**Para** agilizar o atendimento inicial no balcão sem perder a conformidade na emissão da Nota Fiscal.

### Tela do Sistema (Protótipo Validado)
![Tela de Cadastro](Layout_cadastro_cliente_oficina_autoeletrica.png)

---

## ✅ 2. Critérios de Aceite e Regras de Negócio

* **Orçamento Inicial:** Os campos *Nome, Telefone/WhatsApp, Marca, Modelo, Ano, Cor e Placa* são obrigatórios (`*` vermelho).
* **Aprovação / Nota Fiscal:** Os campos *CPF, CEP, Rua, Número, Bairro, Cidade e UF* são opcionais no orçamento, mas tornam-se obrigatórios (`*` azul) para aprovação da Ordem de Serviço e emissão de Nota Fiscal.
* **Campo Opcional:** O campo *RG* é opcional em todas as etapas.

---

## 🔍 3. Cenários e Casos de Teste

| ID | Cenário de Teste | Dados de Entrada | Resultado Esperado | Status |
| :--- | :--- | :--- | :--- | :--- |
| **CT-01** | Cadastro válido apenas para orçamento | Preencher todos os campos com `*` vermelho; deixar dados complementares em branco | Sistema permite salvar o pré-cadastro para gerar orçamento | 🟢 Passou |
| **CT-02** | Tentativa de salvar orçamento sem campo obrigatório | Deixar o campo *Placa* ou *Telefone* em branco e clicar em Salvar | Sistema bloqueia o salvamento e exibe alerta de campo obrigatório | 🟢 Passou |
| **CT-03** | Aprovação de serviço com dados fiscais completos | Preencher campos de orçamento + todos os campos com `*` azul (CPF e endereço) | Sistema libera a aprovação da OS e emissão de Nota Fiscal | 🟢 Passou |
| **CT-04** | Tentativa de aprovar serviço sem CPF ou Endereço | Tentar aprovar OS com campos de `*` azul vazios | Sistema impede a aprovação e exige o preenchimento dos dados fiscais | 🟢 Passou |
| **CT-05** | Cadastro sem preenchimento de RG | Preencher todos os obrigatórios (vermelhos e azuis) e deixar *RG* vazio | Sistema salva o cadastro normalmente sem exigir o RG | 🟢 Passou |

---

## 🛠️ Ferramentas e Conceitos Aplicados
* **Gestão e Rastreabilidade:** Atlassian Jira (Criação de História de Usuário e vinculação de testes).
* **Fundamentos:** Ciclo de Vida de Teste de Software (ISTQB CTFL - Seção 1.4), Análise de Requisitos e Validação de Regras de Negócio.
* **Prototipação de Layout:** Adaptação e revisão de código HTML5 e CSS3 para simulação da interface de usuário e validação visual de campos obrigatórios.
