# Quero Ser Dev: Seu Primeiro Agente de IA com ADK e Antigravity 🚀

Vem comigo criar o seu primeiro agente de IA com ADK e Antigravity! 🤖✨

Este agente será capaz de acessar e gerenciar o seu GitHub de forma autônoma. A grande sacada aqui é o processo de desenvolvimento: usaremos o **Antigravity** como *pair-programmer*, mostrando como ele vasculha localmente arquivos e bibliotecas (`skills`) do **Google ADK** para implementar a conexão **MCP** (*Model Context Protocol*) via HTTP Streamable corretamente.

---

## 📚 Conceitos Básicos

Antes de começarmos, vamos entender as peças desse quebra-cabeça:

*   **ADK (Agent Development Kit):** O framework oficial do Google para construir agentes de IA potentes, modulares e prontos para produção.
*   **Agent:** Uma unidade de inteligência capaz de processar instruções, usar ferramentas e tomar decisões para completar tarefas.
*   **Skills:** São conjuntos de conhecimentos e referências que o Antigravity usa para entender como implementar padrões específicos do ADK.
*   **MCP (Model Context Protocol):** Um protocolo padrão que permite que modelos de IA se conectem de forma segura a fontes de dados e ferramentas externas, como o GitHub.

---

## 🛠️ Passo a Passo

### 1. Preparando o Terreno

*   **Abra o Antigravity:** Inicie seu projeto abrindo uma pasta vazia no seu editor de código com a extensão do Antigravity ativa.
*   **Crie o Ambiente:** No chat do Antigravity, peça:  
    💬 *"Crie e ative um ambiente python para mim, python acima do 3.10."*
*   **Instale o ADK e as Skills:** No seu terminal, rode os comandos para trazer a base do framework e o mapa de referências:
    ```bash
    pip install google-adk
    uvx google-agents-cli setup
    ```

### 2. Scaffold: Criando a Base do Agente

*   **Gerando o Agente Inicial:** No terminal, execute:
    ```bash
    adk create my_agent
    ```
    > O ADK vai gerar automaticamente toda a estrutura na pasta `my_agent/`, incluindo o `agent.py` e um arquivo `.env`.

### 3. Configurando as Credenciais (Google AI Studio)

Para que seu agente "pense", ele precisa de uma chave do Gemini.
1.  Acesse o [Google AI Studio](https://aistudio.google.com/apikey).
2.  Faça login com sua conta Google.
3.  Clique em **"Create API key"**.
4.  Copie a chave gerada.
5.  Abra o arquivo `my_agent/.env` e cole-a na variável `GOOGLE_API_KEY`.

### PASSO 3.1: Rodando o Agente (Teste Base)

*   No terminal, inicie a conversa:
    ```bash
    adk run my_agent
    ```
*   Dê um "Oi" no prompt para confirmar que a comunicação com o LLM está funcionando. Depois, dê `Ctrl+C` para parar.

### 4. A Magia da Refatoração

Agora vamos elevar o nível! Peça ao Antigravity:  
💬 *"Refatore o meu agente inicial para integrar o MCP remoto do github que possui acesso por essa  url https://api.githubcopilot.com/mcp/, garantindo que você use o tipo de transporte **StreamableHTTP** e no headers precisamos passar o token do github.. Além disso, mude o prompt e a instrução dizendo que eu quero que ele seja um agente que gerencia meu portfólio no github, utilizando este MCP do Github para as funcionalidades. Busque nas skills e libs como fazer."*

> **O que acontece:** O Antigravity investiga as `skills` locais do ADK, encontra a classe `StreamableHTTPConnectionParams` e refatora seu código automaticamente!

### 5. Autorizando e Conectando com o GitHub Real

Para a nova funcionalidade funcionar, precisamos de duas coisas no arquivo `.env`:

#### URL Remota:
Adicione no `.env` o entrypoint do MCP do GitHub:
`GITHUB_MCP_URL=https://api.githubcopilot.com/mcp/`

#### O Token do GitHub:
Para provar que o portfólio é seu:
1.  Vá ao seu perfil no GitHub e acesse **Settings**.
2.  No menu lateral, clique em **Developer Settings** (lá no fundo).
3.  Vá em **Personal access tokens** (classic ou Fine-grained tokens).
4.  Clique em **Generate new token**. Dê as permissões necessárias (como `repo` e `read:user`).
5.  Copie o token e cole no seu `.env`:
    `GITHUB_TOKEN=seu_novo_token`

### 6. A Demo Final 🚀

Com tudo configurado, rode o projeto novamente:
```bash
adk run my_agent
```
Teste seu agente! Experimente mandar algo como:  
💬 *"Traga para mim a lista dos meus principais repositórios!"*

---

## 🎬 Encerramento

Viu como é simples criar o seu primeiro agente com ADK e Antigravity? 
Espero que você tenha curtido este tutorial! 

**Desafio para você:** Que tal evoluir esse projeto? Tente implementar e integrar um front-end! Use o Antigravity para te ajudar nessa jornada e não esquece de me contar nos comentários lá no youtube o que você aprontou!