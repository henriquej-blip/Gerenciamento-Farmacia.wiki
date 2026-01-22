## 1. Visão Geral

O modelo de classes foi projetado para representar as **principais entidades e relacionamentos** envolvidos na gestão de uma farmácia de pequeno porte, conforme definido no Documento de Visão e na especificação baseada em **Spec-Driven Development (SDD)**.

O diagrama contempla o controle de **produtos, estoque, vendas e relatórios**, utilizando associações para representar as interações entre as entidades do domínio. O objetivo é garantir clareza estrutural, facilidade de manutenção e aderência às necessidades reais identificadas na entrevista.

---

## 2. Diagrama de Classes

O diagrama de classes apresenta uma visão estrutural do sistema, destacando as entidades centrais do domínio da farmácia e seus relacionamentos. Ele serve como base para a implementação do sistema e para a compreensão do fluxo de dados entre as classes.

*(O diagrama visual será construído posteriormente no draw.io, com base neste catálogo de classes.)*

---

## 3. Catálogo de Classes

A seguir, apresenta-se a descrição detalhada de cada classe, suas responsabilidades e atributos principais.

| Classe | Descrição | Atributos Principais |
|------|-----------|---------------------|
| Usuario | Representa os usuários do sistema que interagem com as funcionalidades da farmácia. | nome, email, senha, perfil |
| Produto | Representa os medicamentos e produtos comercializados pela farmácia. | nome, preco, quantidade, validade, categoria |
| Categoria | Classifica os produtos em grupos para melhor organização. | nome |
| Estoque | Controla a quantidade disponível de cada produto. | quantidadeAtual |
| Venda | Representa uma venda realizada na farmácia. | data, valorTotal |
| ItemVenda | Representa os produtos associados a uma venda. | quantidade, precoUnitario |
| Relatorio | Responsável pela geração de relatórios gerenciais. | tipo, dataGeracao |

---

## 4. Dicionário de Dados

Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

---

### Classe: Usuario

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|------|-----------|------------------|
| nome | String(100) | Nome completo do usuário. | Obrigatório |
| email | String(100) | Email para acesso ao sistema. | Obrigatório, Único |
| senha | String | Senha de autenticação. | Obrigatório |
| perfil | String(30) | Perfil do usuário (Funcionário ou Proprietário). | Obrigatório |

---

### Classe: Produto

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|------|-----------|------------------|
| nome | String(100) | Nome do produto ou medicamento. | Obrigatório |
| preco | Decimal | Preço unitário do produto. | Obrigatório |
| quantidade | Integer | Quantidade em estoque. | Obrigatório |
| validade | Date | Data de validade do produto. | Obrigatório |
| categoria | Categoria | Categoria à qual o produto pertence. | Obrigatório |

---

### Classe: Categoria

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|------|-----------|------------------|
| nome | String(50) | Nome da categoria do produto. | Obrigatório |

---

### Classe: Estoque

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|------|-----------|------------------|
| quantidadeAtual | Integer | Quantidade atual do produto em estoque. | Obrigatório, ≥ 0 |

---

### Classe: Venda

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|------|-----------|------------------|
| data | Date | Data da venda. | Obrigatório |
| valorTotal | Decimal | Valor total da venda. | Obrigatório |

---

### Classe: ItemVenda

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|------|-----------|------------------|
| quantidade | Integer | Quantidade do produto vendido. | Obrigatório, > 0 |
| precoUnitario | Decimal | Preço do produto no momento da venda. | Obrigatório |

---

### Classe: Relatorio

| Atributo | Tipo | Descrição | Regras/Restrições |
|--------|------|-----------|------------------|
| tipo | String(30) | Tipo de relatório (Estoque ou Financeiro). | Obrigatório |
| dataGeracao | Date | Data de geração do relatório. | Obrigatório |

---

## 5. Considerações Finais

Este documento descreve o **modelo conceitual de classes** do Sistema de Gerenciamento de Farmácia, servindo como base para a construção do diagrama UML no draw.io e para a futura implementação do sistema. O modelo foi definido de forma simples, porém consistente, respeitando a realidade da farmácia entrevistada e os princípios da engenharia de software.

