# Node

O Node.js é uma plataforma baseada em JavaScript que permite o desenvolvimento de aplicações escaláveis e de alta performance. Este guia abrange os passos necessários para instalar o Node.js no Windows, macOS e Linux, além de dicas para configuração e resolução de problemas.

---

## 1. Introdução

O Node.js possibilita a execução de JavaScript no lado do servidor, facilitando o desenvolvimento de aplicações web, APIs e outros serviços. Ele vem acompanhado do npm (Node Package Manager), que é essencial para gerenciar dependências em projetos JavaScript.

---

## 2. Requisitos

- **Sistema Operacional:** Windows, macOS ou uma distribuição Linux.
- **Permissões:** Acesso a privilégios administrativos (para instalação de softwares e configuração de variáveis de ambiente).
- **Conexão com a Internet:** Necessária para download dos instaladores e pacotes.

---

## 3. Instalação no Windows

### 3.1. Utilizando o Instalador Oficial
1. **Baixe o Instalador:**
   - Acesse o site oficial do Node.js em [[nodejs.org](https://nodejs.org/)](https://nodejs.org/) e baixe o instalador (.msi) para Windows.
2. **Execute o Instalador:**
   - Clique duas vezes no arquivo baixado e siga as instruções do assistente de instalação. É recomendável manter as opções padrão, a menos que você precise de uma configuração específica.
3. **Verificação:**
   - Abra o Prompt de Comando e digite:
     ```bash
     node -v
     ```
     Esse comando exibirá a versão do Node.js instalada, confirmando que a instalação foi bem-sucedida.

---

## 4. Instalação no macOS

### 4.1. Instalador Oficial (.pkg)
1. **Baixe o Instalador:**
   - No site oficial [[nodejs.org](https://nodejs.org/)](https://nodejs.org/), escolha a versão para macOS e baixe o arquivo .pkg.
2. **Instale:**
   - Execute o instalador e siga as instruções na tela.
3. **Verificação:**
   - Abra o Terminal e execute:
     ```bash
     node -v
     ```
     Se o Node.js estiver corretamente instalado, você verá a versão instalada.

### 4.2. Usando o Homebrew
Se você utiliza o Homebrew, pode instalar o Node.js com um simples comando:
1. **Abra o Terminal e execute:**
   ```bash
   brew install node
   ```
2. **Verifique a Instalação:**
   ```bash
   node -v
   ```

---

## 5. Instalação no Linux

### 5.1. Utilizando o Repositório Oficial (Exemplo: Ubuntu/Debian)
1. **Atualize o Sistema:**
   ```bash
   sudo apt update && sudo apt upgrade
   ```
2. **Instale o Curl (se necessário):**
   ```bash
   sudo apt install curl
   ```
3. **Configure o Repositório do Node.js:**
   - Execute o script oficial para adicionar o repositório:
     ```bash
     curl -fsSL https://deb.nodesource.com/setup_current.x | sudo -E bash -
     ```
4. **Instale o Node.js:**
   ```bash
   sudo apt install -y nodejs
   ```
5. **Verifique a Instalação:**
   ```bash
   node -v
   ```

### 5.2. Usando o NVM (Node Version Manager)
O NVM é uma ferramenta que permite instalar e gerenciar múltiplas versões do Node.js:
1. **Instale o NVM:**
   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.2/install.sh | bash
   ```
   Após a instalação, feche e reabra o terminal ou execute:
   ```bash
   source ~/.bashrc
   ```
2. **Instale a Versão Desejada do Node.js:**
   ```bash
   nvm install node
   ```
   Ou para uma versão específica, substitua `node` por um número de versão, por exemplo, `nvm install 14`.
3. **Verifique a Instalação:**
   ```bash
   node -v
   ```

---

## 6. Configuração Pós-Instalação

### 6.1. Atualização do npm
Após instalar o Node.js, é recomendado atualizar o npm para a versão mais recente:
```bash
npm install -g npm
```

### 6.2. Criação de Projetos
- **Inicialize um Projeto:**
  - Utilize o comando:
    ```bash
    npm init
    ```
    Esse comando cria um arquivo `package.json` para gerenciar as dependências e configurações do projeto.
- **Instale Dependências:**
  - Exemplo, para instalar o framework Express:
    ```bash
    npm install express
    ```

### 6.3. Ferramentas Úteis
- **nodemon:** Para reiniciar automaticamente a aplicação durante o desenvolvimento:
  ```bash
  npm install -g nodemon
  ```

---

## 7. Resolução de Problemas Comuns

- **Variável PATH:**
  - Se o comando `node -v` não funcionar, verifique se o diretório de instalação do Node.js está incluído na variável de ambiente PATH.
- **Permissões:**
  - Em sistemas Linux/macOS, se ocorrerem erros de permissão, tente utilizar `sudo` ou ajuste as permissões do diretório.
- **Conflitos de Versão:**
  - Caso tenha múltiplas versões do Node.js instaladas (especialmente ao usar o NVM), verifique qual versão está ativa com:
    ```bash
    nvm ls
    ```

---

## 8. Conclusão

A instalação do Node.js é simples e adaptável a diferentes ambientes operacionais. Siga as instruções específicas para seu sistema e, em caso de dúvidas ou problemas, consulte a [[documentação oficial do Node.js](https://nodejs.org/en/docs/)](https://nodejs.org/en/docs/) para obter mais informações e suporte. Essa wiki foi criada para servir como um guia prático e rápido para que você possa iniciar seus projetos com Node.js sem complicações.
