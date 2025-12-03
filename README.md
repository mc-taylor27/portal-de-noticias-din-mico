# 📰 Portal de Notícias Dinâmico - PBE

## Aluna
Maria Clara Taylor Pavoni Pereira.


---

##  Descrição do Projeto
Este é um Portal de Notícias Dinâmico desenvolvido como projeto final da Unidade Curricular de **Programação Back-End (PBE)**.

A aplicação utiliza **Node.js** com o framework **Express** e o motor de templates **EJS** para consumir dados em tempo real da **NewsAPI.org**. O projeto demonstra a transformação de um layout estático em uma aplicação completamente dinâmica.

###  Destaques de Implementação
* **Consumo de API Externa:** Utilização da biblioteca `axios` para fazer requisições HTTP.
* **Segurança:** Uso de variáveis de ambiente (`dotenv`) para proteger a chave de acesso da API (`API_KEY`).
* **Tratamento de Erros:** Implementação de bloco `try/catch` para lidar com falhas de conexão da API.
* **Renderização Dinâmica:** Uso do loop `forEach` do EJS para exibir a lista de notícias.

---

##  Como Rodar o Projeto Localmente

Para que o professor/revisor possa testar o projeto, siga os passos abaixo:

### Pré-requisitos
* **Node.js** e **npm** instalados.
* Uma chave de API da NewsAPI.org.

### Passos de Instalação e Execução

1.  **Instalar Dependências:**
    ```bash
    npm install
    ```

2.  **Configurar Variáveis de Ambiente:**
    Crie um arquivo chamado **`.env`** na raiz do projeto e insira sua chave da NewsAPI e a porta (que não está no repositório por segurança):
    ```
    API_KEY=COLE_SUA_CHAVE_AQUI
    PORT=3000
    ```

3.  **Iniciar o Servidor:**
    Execute o arquivo principal (`app.js`):
    ```bash
    node app.js
    ```
    O servidor será iniciado na porta especificada.

4.  **Acessar:**
    Abra seu navegador e acesse:
    ```
    http://localhost:3000
    ```

---

##  Regras de Versionamento (Git)

Este repositório cumpre o requisito de não enviar arquivos sensíveis ou pesados, conforme configurado no arquivo **`.gitignore`**.

### Arquivos Excluídos do Repositório:
* `node_modules/`
* `.env`