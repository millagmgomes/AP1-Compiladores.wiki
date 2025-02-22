# 🏁 **Fase 2: Analisador Sintático**

📌 **Objetivo:** Implementar e testar o **analisador sintático**, garantindo que o código PascalLite siga a gramática definida.  
📌 **Organização:** Cada pessoa pode escolher suas tarefas conforme termina sua parte da **Fase 1**.  
📌 **Metodologia:** As tarefas foram divididas em **partes menores**, facilitando o desenvolvimento e entendimento.  

---

## **🖥️ Desenvolvimento (Quebrado em Partes Menores)**
### 🔹 **Definição e Preparação da Gramática**  
👤 **Pessoa 1** → 📜 **Definir a gramática EBNF completa do PascalLite**.  
👤 **Pessoa 2** → 📜 **Implementar a estrutura base do analisador sintático (setup das funções principais)**.  

### 🔹 **Implementação da Análise Sintática**  
📌 **Reconhecimento das estruturas básicas**  
👤 **Pessoa 3** → 🏗️ **Implementar a análise sintática para declarações (`program`, `var`, `begin`, `end`)**.  
👤 **Pessoa 4** → 🏗️ **Implementar a análise sintática para comandos simples (atribuição, leitura `read()`, escrita `write()`)**.  

📌 **Reconhecimento de estruturas de controle**  
👤 **Pessoa 5** → 🏗️ **Implementar a análise sintática para `if ... then ... else`**.  
👤 **Pessoa 6** → 🏗️ **Implementar a análise sintática para `while ... do`**.  

📌 **Reconhecimento de expressões matemáticas e booleanas**  
👤 **Pessoa 7** → 🏗️ **Implementar a análise sintática para expressões (`+`, `-`, `or`, `*`, `/`, `and`, `div`, `mod`)**.  
👤 **Pessoa 1** → 🏗️ **Implementar a análise sintática para expressões relacionais (`=`, `<>`, `<`, `>`, `<=`, `>=`)**.  

---

## **🔗 Integração**
📌 **Garantir a comunicação entre analisadores**  
👤 **Pessoa 2** → 🔗 **Criar e integrar a função `consome()` para consumir tokens do analisador léxico**.  
👤 **Pessoa 3** → 🔗 **Testar e validar a comunicação entre `consome()` e `obter_atomo()`**.  

---

## **🛠️ Testes e Revisão**  
📌 **Testes individuais**  
👤 **Pessoa 4** → 🛠️ **Escrever e executar testes para declarações e comandos simples**.  
👤 **Pessoa 5** → 🛠️ **Escrever e executar testes para estruturas de controle (`if`, `while`)**.  
👤 **Pessoa 6** → 🛠️ **Escrever e executar testes para expressões matemáticas e booleanas**.  
👤 **Pessoa 7** → 🛠️ **Escrever e executar testes para expressões relacionais**.  

📌 **Testes de integração**  
👤 **Todos** → 🔍 **Revisar as regras gramaticais e validar casos de erro sintático**.  

---

## **📢 Comunicação e Organização**  
🔹 **A Fase 2 será iniciada conforme as tarefas da Fase 1 forem concluídas.**  
🔹 **Cada membro pode escolher uma ou mais tarefas e comunicar no grupo do WhatsApp.**  
🔹 **Os Pull Requests serão revisados e aprovados pela Mila.**  

🚀 **Quando a Fase 2 estiver concluída, avançaremos para ajustes finais e documentação!** 🚀  
