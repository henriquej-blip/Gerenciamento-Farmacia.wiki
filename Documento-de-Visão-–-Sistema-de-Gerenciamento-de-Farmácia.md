# Documento de Visão – Sistema de Gerenciamento de Farmácia

## 1. Escopo do Projeto

O sistema tem como objetivo modernizar e organizar a gestão operacional de uma farmácia de pequeno porte, substituindo controles manuais e planilhas informais por um **software básico de gerenciamento**, alinhado às necessidades reais do negócio identificadas por meio de **entrevistas** e da **engenharia Spec-Driven Development (SDD)**.

O sistema permitirá:
- Cadastro e gerenciamento de medicamentos e produtos;
- Controle de estoque com entrada, saída e alerta de validade;
- Apoio ao processo de compras junto a fornecedores;
- Registro de vendas;
- Controle financeiro básico (entrada e saída);
- Geração de relatórios simples para apoio à tomada de decisão.

O foco principal é **reduzir erros manuais, evitar perdas por vencimento, melhorar a organização do estoque e fornecer informações úteis ao gestor**, respeitando a realidade de uma farmácia familiar.

---

## 2. Problema

Atualmente, a farmácia realiza grande parte de seus controles de forma manual ou com apoio de um software imposto por exigências fiscais, que **não atende às necessidades gerenciais do negócio**.

Não há controle adequado de validade dos medicamentos, organização eficiente das compras, relatórios de estoque nem indicadores financeiros claros. Isso dificulta a tomada de decisão, gera retrabalho e pode ocasionar perdas financeiras silenciosas.

Além disso, os softwares existentes são genéricos, focados em obrigações governamentais, e apresentam baixa usabilidade para o contexto específico da farmácia entrevistada.

---

## 2.1 Instrução do Problema

| Item | Descrição |
|---|---|
| O problema | Falta de um sistema simples e adequado para gerenciar estoque, vendas e validade de medicamentos. |
| Quem é afetado | Proprietários, funcionários da farmácia e clientes. |
| Impacto | Perda de medicamentos por validade, compras mal planejadas, falta de relatórios e decisões baseadas apenas na intuição. |
| Solução | Desenvolver um sistema de gerenciamento básico, orientado por especificação, com foco em estoque, validade, vendas e relatórios. |

---

## 2.2 Problemas a Serem Resolvidos

| Problema | Descrição |
|---|---|
| Falta de controle de validade | Medicamentos próximos ao vencimento não são identificados automaticamente. |
| Estoque desorganizado | Não há visão clara de produtos em falta ou em excesso. |
| Compras manuais | Planejamento de compras feito em papel, sem apoio do sistema. |
| Relatórios inexistentes | Ausência de relatórios financeiros e de estoque confiáveis. |
| Dependência da experiência | Decisões dependem apenas do conhecimento empírico do gestor. |

---

## 3. Partes Interessadas e Usuários

| Parte Interessada | Descrição |
|---|---|
| Proprietário | Responsável pela gestão financeira e estratégica da farmácia. |
| Funcionários | Realizam atendimento, vendas e organização de produtos. |
| Fornecedores | Fornecem medicamentos e produtos para revenda. |
| Sistema | Automatiza controles, gera alertas e relatórios. |

---

## 4. Visão Geral do Produto

O sistema permitirá o gerenciamento digital da farmácia por meio de um fluxo simples:

1. Cadastro de produtos e medicamentos;
2. Controle de entrada e saída de estoque;
3. Registro de vendas;
4. Monitoramento de validade;
5. Geração de relatórios de estoque e financeiro.

O software será desenvolvido com base na abordagem **Spec-Driven Development**, garantindo clareza, rastreabilidade e consistência entre requisitos e implementação.

---

## 4.1 Perspectiva do Produto

Inicialmente, o sistema será básico e focado nas necessidades essenciais da farmácia. Futuramente, poderá evoluir para:
- Integração com sistemas fiscais;
- Apoio a compras inteligentes baseadas em histórico;
- Indicadores sazonais de venda;
- Suporte a serviços farmacêuticos básicos.

---

## 4.2 Resumo dos Recursos

| Recurso | Descrição |
|---|---|
| Cadastro de Produtos | Registro de nome, preço, quantidade e validade. |
| Controle de Estoque | Atualização automática após vendas. |
| Alerta de Validade | Notificação de produtos próximos ao vencimento. |
| Registro de Vendas | Armazenamento de vendas e itens vendidos. |
| Relatórios | Relatórios simples de estoque e financeiro. |
| Organização de Compras | Apoio à identificação de produtos deficitários. |

---

## 5. Recursos do Produto (Funcionalidades)

- Cadastrar, editar e listar produtos;
- Controlar quantidade em estoque;
- Registrar vendas;
- Atualizar estoque automaticamente;
- Emitir alertas de validade;
- Gerar relatórios financeiros e de inventário;
- Consultar histórico de movimentações.

---

## 5.1 Tabela de Funcionalidades

| Funcionalidade | Resumo |
|---|---|
| Cadastrar Produto | Registro completo de medicamentos e produtos. |
| Controlar Estoque | Entrada e saída automática. |
| Registrar Venda | Associação de produtos vendidos. |
| Alerta de Validade | Identificação preventiva de perdas. |
| Relatórios | Apoio à gestão e tomada de decisão. |

---

## 6. Casos de Uso
<img width="723" height="470" alt="Captura de tela 2026-01-21 215848" src="https://github.com/user-attachments/assets/5b6eaa0e-a7a8-4a4f-9ad2-97d01912cf87" />

### 6.1 Casos de Uso Principais

- Cadastrar Produto
- Registrar Venda
- Consultar Estoque
- Gerar Relatório de Estoque
- Gerar Relatório Financeiro

### 6.2 Fluxo dos Casos de Uso

| Caso de Uso | Ator | Descrição |
|---|---|---|
| Cadastrar Produto | Funcionário / Proprietário | Registra novo medicamento no sistema. |
| Registrar Venda | Funcionário | Realiza venda e atualiza estoque. |
| Verificar Validade | Sistema | Analisa produtos próximos ao vencimento. |
| Gerar Relatórios | Proprietário | Consulta dados para decisão gerencial. |

---

## 7. Restrições

### 7.1 Design
- Interface simples e intuitiva;
- Compatível com desktop;
- Foco em usabilidade para usuários leigos em tecnologia.

### 7.2 Segurança
- Validação de dados;
- Controle básico de acesso;
- Integridade das informações de vendas e estoque.

### 7.3 Metodologia
- Desenvolvimento incremental;
- Abordagem Spec-Driven Development (SDD);
- Uso de TypeScript;
- Arquitetura modular e escalável.

---

## 8. Considerações Finais

Este Documento de Visão consolida as necessidades reais da farmácia, alinhando entrevista, especificação técnica e objetivos acadêmicos do projeto de extensão. O sistema proposto busca simplicidade, utilidade prática e base sólida para evolução futura.


