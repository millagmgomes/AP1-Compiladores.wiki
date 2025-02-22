
# 🤝 Guia de Contribuição

> **Este guia orienta os colaboradores do projeto PascalLite em todas as etapas necessárias para contribuir de forma eficaz, desde a clonagem do repositório até a submissão de alterações para revisão.**

---

## 1️⃣ Clonando o Repositório

Para começar a contribuir, é necessário obter uma cópia local do repositório do projeto.

1. **Acesse o Repositório no GitHub:**
   - Navegue até a página principal do repositório do PascalLite no GitHub.

2. **Obtenha o Link do Repositório:**
   - Clique no botão **"Code"** localizado acima da lista de arquivos.
   - Copie a URL fornecida (HTTPS ou SSH).

3. **Clone o Repositório:**
   - Abra o terminal no seu computador.
   - Execute o seguinte comando, substituindo `URL_DO_REPOSITORIO` pela URL copiada:

     ```sh
     git clone URL_DO_REPOSITORIO
     ```

   - Após a conclusão, entre no diretório do projeto:

     ```sh
     cd nome-do-repositorio
     ```

:link: *Referência:* [Clonar um repositório](https://docs.github.com/pt/repositories/creating-and-managing-repositories/cloning-a-repository)

## 2️⃣ Identificando e Atribuindo-se a uma Issue

As **issues** representam tarefas ou problemas a serem resolvidos no projeto.

1. **Acesse as Issues:**
   - No repositório do GitHub, clique na aba **"Issues"**.

2. **Selecione uma Issue:**
   - Analise as issues disponíveis e escolha uma que se alinhe com suas habilidades e interesses.

3. **Atribua-se à Issue:**
   - Clique na issue escolhida.
   - No menu à direita, em **"Assignees"**, clique em **"Assign yourself"** para se responsabilizar por ela.

4. **Comente na Issue:**
   - Deixe um comentário informando que você iniciará o trabalho na tarefa, para manter a equipe ciente.

---

## 3️⃣ Criando uma Branch para a Issue

Para manter o histórico de commits organizado, crie uma nova branch específica para a issue.

1. **Atualize a Branch Principal:**
   - Certifique-se de estar na branch `main` e atualize-a:

     ```sh
     git checkout main
     git pull origin main
     ```

2. **Crie e Mude para a Nova Branch:**
   - Utilize o seguinte comando, substituindo `numero-da-issue` e `descricao-breve` conforme apropriado:

     ```sh
     git checkout -b issue-#numero-da-issue-descricao-breve
     ```

   - Exemplo para a issue #15 sobre correção de bugs no lexer:

     ```sh
     git checkout -b issue-15-correcao-bug-lexer
     ```

:link: *Referência:* [Trabalhando com Branches e Pull Requests - EHeidi.dev](https://br.eheidi.dev/git-github/04-branch-e-pull-request/)

---

## 4️⃣ Desenvolvendo e Testando

Com a nova branch criada, implemente as alterações necessárias.

1. **Faça as Modificações:**
   - Edite o código conforme a descrição da issue.

2. **Teste as Alterações:**
   - Execute os testes existentes para garantir que suas mudanças não introduziram novos problemas.
   - Se necessário, adicione novos testes para cobrir as alterações realizadas.

---

## 5️⃣ Comitando as Alterações

Após desenvolver e testar, registre suas alterações no repositório local.

1. **Adicione as Alterações:**
   - Inclua os arquivos modificados para commit:

     ```sh
     git add .
     ```

2. **Faça o Commit:**
   - Registre as alterações com uma mensagem clara e concisa:

     ```sh
     git commit -m "Descrição breve das alterações realizadas"
     ```

   - Exemplo:

     ```sh
     git commit -m "Corrige bug no analisador léxico relacionado ao reconhecimento de identificadores"
     ```

---

## 6️⃣ Enviando a Branch para o Repositório Remoto

Para que outros possam revisar suas alterações, envie sua branch para o GitHub.

1. **Envie a Branch:**

   ```sh
   git push origin nome-da-branch
   ```

   - Usando o exemplo anterior:

     ```sh
     git push origin issue-15-correcao-bug-lexer
     ```

---

## 7️⃣ Criando um Pull Request

Um **Pull Request (PR)** solicita a incorporação de suas alterações na branch principal do projeto.

1. **Inicie o Pull Request:**
   - No repositório no GitHub, você verá um botão **"Compare & pull request"** após enviar sua branch. Clique nele.

2. **Detalhe o Pull Request:**
   - Forneça um título descritivo e uma explicação detalhada das alterações realizadas.
   - Referencie a issue correspondente usando `#numero-da-issue`.

3. **Submeta o Pull Request:**
   - Clique em **"Create pull request"** para enviar sua contribuição para revisão.

:link: *Referência:* [Como criar um Pull Request no GitHub - DigitalOcean](https://www.digitalocean.com/community/tutorials/como-criar-um-pull-request-no-github-pt)

---

## 8️⃣ Acompanhando a Revisão

Após submeter o PR, acompanhe o processo de revisão.

1. **Responda aos Feedbacks:**
   - Esteja atento a comentários ou solicitações de mudanças por parte dos revisores.
   - Faça as alterações necessárias e atualize o PR conforme o feedback recebido.

2. **Mantenha a Comunicação:**
   - Utilize os comentários do PR para esclarecer dúvidas e fornecer informações adicionais, se necessário.

---

## 9️⃣ Conclusão

Seguindo este guia, você contribuirá de forma organizada e eficiente para o projeto PascalLite. A colaboração estruturada garante um desenvolvimento coeso e facilita a integração das contribuições de todos os membros da equipe.

*Nota:* Para dúvidas ou suporte adicional, entre em contato através das issues ou do grupo de comunicação estabelecido pela equipe.
