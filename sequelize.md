<h1>Glossário</h1>

1. [Página Inicial](Home).
2. [O que é uma API](1-O-que-é-uma-api).
3. [Como criar um Servidor Inicial](2-Servidor-Inicial).
4. [Baixando e Configurando o Express](3-Configurando-Express).
5. [Configurando o Sequelize para o Banco de Dados](4-Configurando-Banco-de-Dados).
6. [Criando um Model](5-Criando-um-Model).
7. [Criando um Controller](6-Criando-um-Controller).
8. [Criando um Route](7-Criando-um-Route).
9. [Tratamento de Erros Globais](8-Tratamento-de-Erros-Globais).
10. [Conectando o Banco de Dados no Servidor](9-Conectando-Banco-de-Dados).
11. [Testando a API](10-Testando-a-API).

---

# Entendo e utilizando o Sequelize

### Instalando Sequelize no Nodejs

* O Sequelize necessita do módulo `mysql2` para funcionar, por isso ele é baixado primeiro:

```shell
> npm install --save mysql2
```

* O Sequelize possui dois módulos que são baixados, um deles é o `sequelize` e o outro é o `sequelize-cli`:
  * `sequelize` é o principal para ser baixado, é ele que iremos usar para construir o nosso projeto
  * `sequelize-cli` é um auxiliar de comandos no terminal que nos ajuda a facilitar alguns trabalhos

```shell
> npm install --save sequelize
```

```shell
> npm install --save sequelize-cli
```

---

<img src="../images/sequelize/sequelize-install.png">

---

<img src="../images/sequelize/sequelize-cli-install.png">

---

