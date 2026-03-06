
# Evidências dos Testes

Abaixo estão algumas evidências coletadas durante a execução dos testes no sistema.

---

## CT-01 - Cadastro de curso com dados válidos

![Formulário preenchido](cadastro-curso-formulario.jpeg)

![Curso na listagem](cadastro-curso-listagem.jpeg)
---

## CT-04 - Cadastro de curso sem preencher campos obrigatórios

O sistema permitiu cadastrar curso sem preencher os campos obrigatórios.

![Cadastro sem campos](bug-cadastro-sem-campos.jpeg)

---

## CT-05 - Cadastro com datas inválidas

Foi possível cadastrar um curso com data de término anterior à data de início.

![Datas inválidas](bug-data-invalida.jpeg)

---

## CT-11 - Exclusão de curso não funciona

Ao clicar em excluir curso, o sistema exibe mensagem de sucesso, porém o curso permanece na lista.

![Bug exclusão](bug-exclusao.jpeg)

---

## CT-13 - Curso cadastrado não possui página de detalhes

Ao clicar no curso na listagem, nenhuma ação é executada.

![Bug detalhes curso](bug-detalhes.jpeg)
