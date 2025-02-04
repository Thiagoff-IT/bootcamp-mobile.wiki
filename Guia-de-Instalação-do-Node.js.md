# 🚀 Wiki de Instalação do Node.js

O Node.js é uma plataforma que permite executar JavaScript no lado do servidor, possibilitando a criação de aplicações escaláveis e de alta performance. Este guia foi elaborado para auxiliar na instalação do Node.js em diversos sistemas operacionais, com dicas e recursos úteis.

---

## 📋 1. Introdução

O Node.js torna possível o desenvolvimento de aplicações web, APIs e outros serviços utilizando JavaScript. Ele inclui o **npm** (Node Package Manager), essencial para gerenciar pacotes e dependências em seus projetos.

---

## ⚙️ 2. Requisitos

- **Sistema Operacional:** Windows, macOS ou Linux.
- **Permissões:** Acesso administrativo para instalação e configuração.
- **Internet:** Necessária para baixar instaladores e pacotes.

---

## 🖥️ 3. Instalação no Windows

### 🔹 3.1. Utilizando o Instalador Oficial

1. **Baixar o Instalador:**
   - Visite o site oficial: [[nodejs.org](https://nodejs.org/)](https://nodejs.org/) e baixe o instalador (.msi) para Windows.
   - ![Download Icon](https://img.icons8.com/color/48/000000/download.png)

2. **Executar o Instalador:**
   - Dê um duplo clique no arquivo baixado e siga as instruções do assistente.
   - Mantenha as opções padrão, a menos que tenha necessidades específicas.

3. **Verificar a Instalação:**
   - Abra o **Prompt de Comando** e execute:
     ```bash
     node -v
     ```
   - A versão do Node.js instalada será exibida, confirmando a instalação.

---

## 🍎 4. Instalação no macOS

### 🔹 4.1. Utilizando o Instalador Oficial (.pkg)

1. **Baixar o Instalador:**
   - Acesse [[nodejs.org](https://nodejs.org/)](https://nodejs.org/) e faça o download do arquivo .pkg para macOS.
   - ![Mac Icon](https://img.icons8.com/color/48/000000/mac-os.png)

2. **Instalar:**
   - Execute o instalador e siga as instruções na tela.

3. **Verificar a Instalação:**
   - Abra o **Terminal** e execute:
     ```bash
     node -v
     ```

### 🔹 4.2. Usando o Homebrew

1. **Instalar via Homebrew:**
   - Se você possui o Homebrew, abra o Terminal e execute:
     ```bash
     brew install node
     ```
   - ![Homebrew Icon](https://img.icons8.com/color/48/000000/terminal.png)

2. **Verificar a Instalação:**
   - Execute:
     ```bash
     node -v
     ```

---

## 🐧 5. Instalação no Linux

### 🔹 5.1. Usando o Repositório Oficial (Ex: Ubuntu/Debian)

1. **Atualizar o Sistema:**
   ```bash
   sudo apt update && sudo apt upgrade
   ```
   - ![Update Icon](https://img.icons8.com/color/48/000000/update-left-rotation.png)

2. **Instalar o Curl (se necessário):**
   ```bash
   sudo apt install curl
   ```

3. **Adicionar o Repositório do Node.js:**
   ```bash
   curl -fsSL https://deb.nodesource.com/setup_current.x | sudo -E bash -
   ```

4. **Instalar o Node.js:**
   ```bash
   sudo apt install -y nodejs
   ```

5. **Verificar a Instalação:**
   ```bash
   node -v
   ```

### 🔹 5.2. Usando o NVM (Node Version Manager)

O **NVM** permite instalar e gerenciar múltiplas versões do Node.js.

1. **Instalar o NVM:**
   ```bash
   curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.2/install.sh | bash
   ```
   - Após a instalação, feche e reabra o terminal ou execute:
     ```bash
     source ~/.bashrc
     ```
   - ![NVM Icon](https://img.icons8.com/color/48/000000/code.png)

2. **Instalar uma Versão do Node.js:**
   - Para instalar a versão mais recente:
     ```bash
     nvm install node
     ```
   - Ou instale uma versão específica (por exemplo, a versão 14):
     ```bash
     nvm install 14
     ```

3. **Verificar a Instalação:**
   ```bash
   node -v
   ```

---

## 🔧 6. Configuração Pós-Instalação

### 🔹 6.1. Atualizar o npm

Atualize o npm para garantir que você esteja usando a versão mais recente:
```bash
npm install -g npm
```
- ![npm Icon](https://img.icons8.com/color/48/000000/npm.png)

### 🔹 6.2. Inicializar um Projeto

1. **Criar um Projeto:**
   - No diretório do seu projeto, execute:
     ```bash
     npm init
     ```
   - Isso criará um arquivo `package.json` para gerenciar as dependências.

2. **Instalar Dependências:**
   - Exemplo: para instalar o framework Express:
     ```bash
     npm install express
     ```

### 🔹 6.3. Ferramentas Úteis

- **nodemon:** Ferramenta que reinicia automaticamente sua aplicação durante o desenvolvimento.
  ```bash
  npm install -g nodemon
  ```
  - ![Nodemon Icon](https://img.icons8.com/color/48/000000/refresh.png)

---

## ❗ 7. Resolução de Problemas Comuns

- **Variável PATH:**
  - Se o comando `node -v` não funcionar, verifique se o diretório de instalação está no PATH.
- **Permissões:**
  - Em Linux/macOS, use `sudo` ou ajuste as permissões, se necessário.
- **Conflitos de Versão:**
  - Ao usar o NVM, confira a versão ativa com:
    ```bash
    nvm ls
    ```

---

## 🎯 8. Conclusão

A instalação do Node.js é simples e adaptável a diversos ambientes. Siga as instruções conforme o seu sistema operacional e, se precisar de ajuda adicional, consulte a [[documentação oficial do Node.js](https://nodejs.org/en/docs/)](https://nodejs.org/en/docs/) para obter mais informações e suporte.

Este guia foi criado para facilitar o início de seus projetos com Node.js, reunindo dicas práticas e recursos visuais para uma melhor compreensão dos passos de instalação.
