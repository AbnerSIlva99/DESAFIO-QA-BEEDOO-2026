bugs-encontrados.md
# Bugs Encontrados - Módulo de Cursos

Durante a execução dos testes foram identificados alguns comportamentos inconsistentes no sistema.

---

# Bug 01 - Curso não é removido após exclusão

**ID:** BUG-01  
**Severidade:** Alta  
**Prioridade:** Alta  
**Status:** Aberto  

## Descrição

Ao tentar excluir um curso cadastrado, o sistema exibe uma mensagem de sucesso informando que o curso foi removido, porém o curso continua sendo exibido na lista mesmo após atualizar a página.

## Passos para reproduzir

1. Acessar a página **Listar cursos**
2. Selecionar um curso previamente cadastrado
3. Clicar no botão **Excluir curso**
4. Confirmar a exclusão (se houver confirmação)

## Resultado esperado

O curso deve ser removido da lista e não deve mais aparecer na página após a exclusão.

## Resultado obtido

O sistema exibe uma mensagem de sucesso indicando que o curso foi excluído, porém o curso continua sendo exibido na lista.

## Evidência

Captura de tela disponível na pasta **evidencias**.

---

# Bug 02 - Sistema permite cadastro com datas inválidas

**ID:** BUG-02  
**Severidade:** Média  
**Prioridade:** Média  
**Status:** Aberto  

## Descrição

O sistema permite o cadastro de cursos mesmo quando a data de término é anterior à data de início, o que gera inconsistência nas informações cadastradas.

## Passos para reproduzir

1. Acessar a página **Cadastrar curso**
2. Preencher os campos obrigatórios do formulário
3. Informar uma **data de início posterior à data de término**
4. Clicar em **Cadastrar curso**

## Resultado esperado

O sistema deve validar as datas e impedir o cadastro, exibindo uma mensagem informando que a data de término não pode ser menor que a data de início.

## Resultado obtido

O sistema permite o cadastro do curso mesmo com datas inválidas.

## Evidência

Captura de tela disponível na pasta **evidencias**.
