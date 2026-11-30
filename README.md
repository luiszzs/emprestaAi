# Empresta Aí

Já emprestou algo para um amigo e esqueceu com quem estava? 
O **Empresta Aí** ajuda você a anotar tudo o que emprestou, 
para quem e quando deve voltar.

## O que é?

Um programa simples para controlar empréstimos entre amigos. 
Para cada empréstimo, ele guarda:

- O objeto emprestado;
- O nome do amigo;
- O dia da semana em que você emprestou;
- O dia da semana em que o objeto deve ser devolvido;
- Se já foi devolvido ou ainda está emprestado.

Tudo fica salvo automaticamente no seu computador, então as 
informações continuam lá quando você abrir o programa de novo.

## Como funciona?

Você usa o programa por um menu na tela do terminal, 
escolhendo uma opção pelo número:

1. **Cadastrar empréstimo:** informe o objeto, o nome do amigo 
   e os dias do empréstimo e da devolução.
2. **Listar todos os empréstimos:** mostra tudo o que já foi registrado.
3. **Listar empréstimos pendentes:** mostra só o que ainda não voltou.
4. **Registrar devolução:** informe o número (ID) do empréstimo 
   para marcá-lo como devolvido.
5. **Excluir empréstimo:** informe o ID para apagar o registro.
6. **Sair.**

### Dias da semana

Os dias são escolhidos por números:

| Número | Dia da semana |
| ------ | ------------- |
| 1 | Segunda-feira |
| 2 | Terça-feira |
| 3 | Quarta-feira |
| 4 | Quinta-feira |
| 5 | Sexta-feira |
| 6 | Sábado |
| 7 | Domingo |

O programa também avisa quando algo está errado, como:

- Um campo em branco;
- Um dia fora do intervalo de 1 a 7;
- Um ID que não existe.

## Como usar

### Pré-requisitos

- [Node.js](https://nodejs.org/) (versão 18 ou superior);
- NPM.

### Instalação

Abra o terminal dentro da pasta do projeto.

Na primeira vez, instale as dependências:

```bash
npm install
```

### Executando o programa

Para abrir o programa, execute:

```bash
npm start
```

Escolha as opções pelo menu e siga as perguntas na tela.

## Bom saber

- Cada empréstimo recebe um número (ID) automaticamente.
- Use esse número para registrar a devolução ou excluir um empréstimo.
- Só são registrados os dias da semana, não a data completa.

## API com Express

Além do menu no terminal, o **Empresta Aí** pode funcionar 
como um pequeno servidor.

Assim, outros programas, aplicativos ou ferramentas de teste, 
como o [Bruno](https://www.usebruno.com/), conseguem consultar 
e alterar os empréstimos.

O projeto já possui uma coleção pronta para testes na pasta 
`colecao`.

Os dados são os mesmos do menu do terminal.

### Iniciando o servidor

No terminal, dentro da pasta do projeto, execute:

```bash
node servidor.js
```

O servidor ficará disponível no endereço:

[http://localhost:3000](http://localhost:3000)

Caso prefira um modo que reinicia automaticamente quando 
você altera o código, execute:

```bash
npm run dev
```

### Funcionalidades da API

- Ver todos os empréstimos;
- Ver apenas os empréstimos pendentes;
- Ver quantos empréstimos existem no total;
- Buscar um empréstimo pelo número (ID);
- Cadastrar um novo empréstimo;
- Marcar um empréstimo como emprestado ou devolvido;
- Excluir um empréstimo.

Para cadastrar um novo empréstimo, é necessário informar 
o objeto, a pessoa, o dia do empréstimo e o dia da devolução 
(números de 1 a 7).

### Exemplos de rotas

Todos os endereços começam com `/emprestimos`.

| Rota | Descrição |
| ---- | --------- |
| `/emprestimos` | Lista todos os empréstimos |
| `/emprestimos/pendentes` | Lista os empréstimos pendentes |
| `/emprestimos/1` | Busca o empréstimo com ID 1 |

### Tratamento de erros

Quando algo dá errado, o servidor responde com uma mensagem 
explicando o motivo, como:

- Campos obrigatórios não preenchidos;
- Dias inválidos;
- Empréstimo não encontrado.

> **Observação:** o menu do terminal e o servidor utilizam 
> o mesmo arquivo de dados. Portanto, execute os dois sempre 
> a partir da pasta do projeto.

## Tecnologias utilizadas

- JavaScript;
- Node.js;
- NPM;
- Express;
- Prompt-sync;
- FS Module;
- Bruno.

---
