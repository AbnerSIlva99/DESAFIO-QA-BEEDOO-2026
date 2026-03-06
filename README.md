# DESAFIO-QA-BEEDOO-2026

## Objetivo da aplicação

A aplicação tem como objetivo permitir o **cadastro e a visualização de cursos**.

Por meio da interface, o usuário pode adicionar novos cursos informando dados como nome do curso, descrição, instrutor, URL da imagem de capa, datas do curso, número de vagas e tipo de curso.

Após o cadastro, os cursos devem ser exibidos em uma lista, permitindo que o usuário visualize as principais informações e também realize a exclusão de cursos cadastrados.

---

## Principais fluxos disponíveis

Durante a análise da aplicação, foram identificados dois fluxos principais:

### 1. Cadastro de curso

Permite que o usuário registre um novo curso através de um formulário.

Etapas do fluxo:

1. Acessar a página **Cadastrar curso**
2. Preencher os campos do formulário
3. Clicar no botão **Cadastrar curso**
4. O sistema deve cadastrar o curso e exibi-lo na lista de cursos

---

### 2. Listagem e exclusão de cursos

Permite visualizar os cursos cadastrados e realizar a exclusão.

Etapas do fluxo:

1. Acessar a página **Listar cursos**
2. Visualizar os cursos cadastrados
3. Clicar no botão **Excluir curso**
4. O curso deveria ser removido da lista

---

## Pontos mais críticos para teste

Durante a análise da aplicação, alguns pontos foram identificados como críticos para garantir o funcionamento correto do sistema.

### Validação de dados do formulário

O sistema deve validar corretamente os dados inseridos pelo usuário para evitar inconsistências, como:

- cadastro de cursos com campos obrigatórios vazios
- número de vagas negativo
- datas inválidas (data de término menor que a data de início)

---

### Integridade das informações exibidas

Após o cadastro, os cursos devem ser exibidos corretamente na listagem, contendo todas as informações relevantes inseridas pelo usuário.

---

### Funcionalidade de exclusão de cursos

A exclusão de cursos é uma funcionalidade importante para a gestão das informações cadastradas.

Durante os testes realizados foi observado que o sistema exibe uma mensagem de sucesso ao excluir um curso, porém o item permanece na lista, indicando possível inconsistência no comportamento da aplicação.

---

### Feedback ao usuário

As mensagens exibidas pelo sistema devem refletir corretamente o resultado da ação realizada, garantindo clareza e confiabilidade na interação com o usuário.

---

## Estrutura do repositório

Este repositório contém:

- **test-cases**: cenários e casos de teste executados
- **bug-reports**: documentação dos bugs encontrados
- **evidencias**: capturas de tela dos testes realizados

  ---

## Casos de Teste

Os cenários e casos de teste foram documentados em uma planilha do Google Sheets.

A planilha contém os testes relacionados ao fluxo principal da aplicação, cenários negativos, validações de campos e comportamentos inesperados.

Link da planilha:
https://docs.google.com/spreadsheets/d/1XdMHD848v_PLOeBg1UGVhOSWLwHyFBHjMXVEaoMVzC8/edit?usp=sharing

---

## Sistema testado

Aplicação utilizada para execução dos testes:

https://creative-sherbet-a51eac.netlify.app/
