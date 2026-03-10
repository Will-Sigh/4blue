# Desafio Técnico – Automação de Matrículas

Este repositório contém a solução do desafio técnico utilizando **n8n**.

A automação recebe dados de novos alunos, valida as informações, registra a matrícula e envia uma confirmação.

---

## 🎥 Vídeo de explicação

Apresentação do fluxo via Loom:

https://www.loom.com/share/6d279599042e41c882d78871f4931b27

---

## 🗺️ Fluxograma do processo

Também criei um fluxograma para ilustrar a lógica da automação e facilitar o entendimento do processo:

https://miro.com/app/board/uXjVG1EIlx4=/?share_link_id=576377076284

---

## ⚙️ Como funciona a automação

O fluxo possui as seguintes etapas:

1. **Recebimento dos dados**  
   Os dados do aluno chegam via Webhook contendo:
   - nome
   - email
   - data de nascimento
   - telefone
   - curso escolhido

2. **Validação e tratamento dos dados**  
   - formatação do nome
   - verificação do email
   - conversão da data
   - limpeza do telefone
   - validação do curso

3. **Verificação de matrícula existente**  
   O fluxo verifica se já existe uma matrícula com o mesmo email para evitar duplicidade.

4. **Registro da matrícula**  
   Se os dados estiverem corretos, a matrícula é registrada.

5. **Confirmação ao aluno**  
   Após o cadastro, o aluno recebe uma mensagem confirmando a matrícula.

---

## Observação sobre o ambiente do teste

Alguns nós exigiam credenciais externas (como banco de dados e Gmail).  
Para manter a segurança das credenciais pessoais, algumas adaptações foram feitas para simular o funcionamento completo da automação.

---

## Arquivos do repositório

- `workflow.json` → exportação do fluxo criado no n8n.

---

## Autor

Willian Sighinolfi  
https://github.com/Will-Sigh