# 🌐 Programação Web na PUCPR

> *"A web é a maior plataforma já criada. Entender como ela funciona, de verdade, é entender como o mundo se conecta."*

Um repositório de estudo que documenta a minha jornada na disciplina de **Programação Web** da PUCPR, do primeiro `<html>` até uma aplicação completa com **interface, servidor em PHP e banco de dados MySQL**. Cada pasta registra uma camada nova de conhecimento, e este README se concentra em explicar os **conceitos** por trás de cada uma delas.

> ⚠️ Este repositório está em constante atualização conforme a disciplina avança.

---

## 📑 Sumário

- [🎯 Visão Geral](#-visão-geral)
- [📊 O Repositório em Números](#-o-repositório-em-números)
- [🧰 Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [🧠 Parte Conceitual](#-parte-conceitual)
- [🧩 Arquitetura](#-arquitetura)
- [🔧 Parte Técnica](#-parte-técnica)
- [📚 Glossário](#-glossário)
- [✅ Conferências Realizadas](#-conferências-realizadas)
- [📁 Estrutura do Repositório](#-estrutura-do-repositório)
- [🚀 Como Executar](#-como-executar)
- [⏳ Evolução do Projeto](#-evolução-do-projeto)
- [🔬 Observações Técnicas](#-observações-técnicas)
- [👥 Autor](#-autor)

---

## 🎯 Visão Geral

O repositório reúne os exemplos vistos em sala, os exercícios feitos de forma independente, uma revisão e cinco práticas avaliativas. A organização por aulas permite acompanhar a evolução de forma linear, e cada pasta de aula se divide em `aula/`, com o que foi visto em sala, e `Exercicio/`, com o que foi construído depois.

A progressão tem uma lógica clara. Primeiro vem a **estrutura** das páginas (HTML), depois a **apresentação** (CSS), depois o **comportamento** no navegador (JavaScript), depois a geração de interface a partir de **dados**, e por fim a conversa com um **servidor** que guarda informações em arquivo e, na última aula, em um **banco de dados relacional**. Ao final, as três camadas de uma aplicação web (interface, servidor e dados) já funcionam juntas.

```mermaid
flowchart LR
    A1["Aula 1<br/>HTML"] --> A2["Aula 2<br/>CSS"] --> A3["Aula 3<br/>JavaScript e DOM"] --> A4["Aula 4<br/>Dados dinâmicos"] --> A5["Aula 5<br/>PHP e JSON"] --> A6["Aula 6<br/>Persistência em arquivo"] --> A7["Aula 7<br/>MySQL e PDO"]
```

---

## 📊 O Repositório em Números

| 📦 Item | 🔢 Valor |
|---|---|
| Aulas | 7 |
| Revisão | 1 |
| Práticas avaliativas | 5 |
| Período dos commits | 03/08/2026 a 27/10/2026 |
| Commits | 83 |
| Linhas de HTML | 1.070 |
| Linhas de CSS | 1.313 |
| Linhas de JavaScript | 837 |
| Linhas de PHP | 227 |
| Linhas de SQL | 62 |
| Tabelas no banco da aula 7 | 4 |

---

## 🧰 Tecnologias Utilizadas

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 🧠 Parte Conceitual

### 🌍 Como a web funciona

Toda aplicação web é uma conversa entre um **cliente**, que é o navegador, e um **servidor**, que é um programa sempre à espera de pedidos. O cliente envia uma **requisição HTTP** com um verbo (`GET` para ler, `POST` para criar), um endereço e, às vezes, um corpo de dados. O servidor processa o pedido e devolve uma **resposta** com um código de status e um conteúdo, que pode ser uma página, uma imagem ou dados em JSON.

Essa conversa explica a divisão do repositório em duas metades. Nas aulas 1 a 4 existe apenas o cliente, e o navegador abre arquivos locais. A partir da aula 5 aparece o servidor, escrito em PHP, e com ele o conceito de **front-end** (o que roda no navegador) e **back-end** (o que roda no servidor). Cada lado tem responsabilidades próprias, e o ponto central do semestre foi entender o que pertence a cada um.

### 🧱 HTML, a estrutura (aula 1)

O HTML descreve **o que existe na página**, e não como ela se parece. A primeira aula é um formulário que explora os tipos de campo (`text`, `email`, `number`, `range`, `radio`, `checkbox`) e o elemento `select`. Cada tipo de `input` já carrega comportamento embutido, porque o navegador valida o formato de um e-mail, abre o teclado numérico em um campo de número e desenha um controle deslizante para o `range`. Escolher o tipo certo é uma forma gratuita de validação e de acessibilidade.

O elemento `label` associa um texto ao seu campo, o que melhora a leitura por tecnologias assistivas e aumenta a área clicável. A página também mostra que estrutura e conteúdo são coisas distintas dos estilos, uma separação que organiza todo o resto do semestre.

### 🎨 CSS, a apresentação (aula 2)

O CSS descreve **como a estrutura se apresenta**. A aula 2 introduziu os seletores (por elemento, por classe e por posição, como `tr:nth-child(even)` para zebrar tabelas), o **modelo de caixa** (conteúdo, `padding`, `border` e `margin` ao redor de todo elemento) e as cores, incluindo `linear-gradient` para fundos.

O conceito mais importante foi o **Flexbox**. Com `display: flex`, um contêiner passa a distribuir seus filhos em uma direção, e três propriedades controlam o resultado, que são `flex-direction` (a direção do eixo principal), `justify-content` (o alinhamento ao longo desse eixo) e `align-items` (o alinhamento no eixo transversal). Esse mecanismo substituiu truques antigos de posicionamento e é a base de todos os layouts do repositório, dos cartões de quadrinhos às páginas centralizadas das práticas.

As **unidades relativas** (`%`, `vh`, `vw`) também apareceram cedo. Um cartão com `width: 20%` e `height: 65vh` se adapta ao tamanho da janela, enquanto `px` fixaria o tamanho. A cascata completa a ideia, já que várias regras podem atingir o mesmo elemento e o navegador resolve o conflito pela especificidade e pela ordem.

### ⚡ JavaScript no navegador (aula 3)

O JavaScript acrescenta **comportamento**. O conceito que sustenta tudo é o **DOM** (Document Object Model), a representação da página como uma árvore de objetos que o código pode ler e modificar. O ciclo básico se repete em todos os exercícios, que é localizar um elemento com `getElementById`, escutar um **evento** como `onclick`, ler o que o usuário digitou em `.value` e atualizar a página com `innerHTML` ou `classList`.

Três ideias merecem destaque nessa aula.

- **Tipos e conversão.** Tudo que sai de um campo de formulário chega como texto, e por isso a calculadora converte com `Number()` antes de somar. Sem isso, `"2" + "3"` resultaria em `"23"`.
- **Mostrar e esconder por classe.** Em vez de mexer em estilos pelo JavaScript, o código adiciona e remove uma classe (`escondido`, definida com `display: none`) e deixa a aparência a cargo do CSS. É uma divisão de papéis limpa, em que o JS decide **quando** e o CSS decide **como**.
- **Navegação entre páginas.** A atribuição a `window.location.href` leva o navegador a outra página, e foi assim que os projetos ganharam várias telas sem nenhum framework.

O atributo `defer` nas tags `script` garante que o JavaScript só execute depois de o HTML ter sido lido por inteiro, o que evita procurar elementos que ainda não existem. Dos 30 arquivos HTML com script no repositório, 29 usam `defer`.

### 🧩 Interface a partir de dados (aula 4)

A aula 4 mudou a forma de pensar a interface. Em vez de escrever cada linha de uma tabela à mão, os dados ficam em um **array de objetos** e o código **transforma dados em HTML**. A combinação de `map`, que converte cada objeto em um trecho de marcação, `join`, que une os trechos em um único texto, e **template literals**, que permitem inserir valores com `${...}`, virou o padrão de renderização de todo o semestre.

Esse é um primeiro contato com a **programação declarativa**. O código descreve o resultado desejado ("para cada item, uma linha da tabela") em vez de controlar cada passo de um laço. A separação entre dado e apresentação também traz um ganho prático, porque trocar o conteúdo de uma tabela passa a ser só alterar o array. O exercício de cartões foi além e usou `slice` para **agrupar** os itens em linhas de quatro, mostrando que a mesma ideia serve para layouts mais elaborados.

### 🔌 Cliente e servidor conversam (aula 5)

A aula 5 é o ponto de virada do semestre, porque o navegador passou a falar com um servidor. O conceito central é a **API**, uma interface por meio da qual dois programas trocam dados sem se preocupar com a aparência. O formato escolhido foi o **JSON**, um texto estruturado que as duas linguagens entendem. O JavaScript usa `JSON.stringify` para transformar um objeto em texto antes de enviar, e o PHP usa `json_decode` para reconstruir os dados do outro lado e `json_encode` para responder.

A chamada em si usa `fetch`, que é **assíncrono**. Como a resposta de um servidor leva um tempo imprevisível, `fetch` devolve uma **Promise**, uma promessa de resultado futuro, e o código registra com `.then` o que fazer quando ela chegar. Essa é a ideia mais difícil da aula, porque o programa não para para esperar, e o código que depende da resposta precisa viver dentro do `.then`.

Dois conceitos de segurança aparecem logo na primeira conversa.

- **CORS e Same-Origin Policy.** Por padrão, o navegador impede que uma página de uma origem leia respostas de outra, e uma origem é a combinação de protocolo, endereço e porta. Como o front-end e o servidor PHP ficam em origens diferentes, o PHP precisa declarar com o cabeçalho `Access-Control-Allow-Origin` quem pode conversar com ele.
- **Hash de senha.** A senha chega ao servidor e é gravada como `sha1($senha)`, de modo que o arquivo nunca guarda o texto original. A aula usa o SHA-1 como demonstração do conceito, e em sistemas reais a prática atual é usar `password_hash`, que adiciona sal e custo de processamento ajustável.

### 🔁 Persistência e o ciclo completo (aula 6)

A aula 5 grava apenas um registro, que é sobrescrito a cada envio. A aula 6 resolveu isso com o padrão **ler, modificar e gravar**. O servidor lê o arquivo JSON inteiro, acrescenta o novo registro à lista e grava tudo de volta, o que transforma um arquivo em um **mini banco de dados**. Foi também a primeira vez em que o fluxo completo funcionou, com o formulário enviando um `POST`, o servidor guardando, e a página buscando os dados com um `GET` para atualizar a tabela.

A separação entre **criar e ler** ficou explícita em dois arquivos PHP, `cadastro-dados.php` e `get-dados.php`. Esse desenho é a semente de uma **API REST**, em que os verbos HTTP expressam a intenção de cada chamada.

O conceito novo de protocolo foi o **preflight**. Quando uma página envia um `POST` com `Content-Type: application/json` para outra origem, o navegador primeiro faz uma requisição `OPTIONS` para perguntar se aquilo é permitido. O servidor responde com status `204` (sem conteúdo) e só então o envio real acontece. O exercício da aula também introduziu `async/await`, uma sintaxe que faz código assíncrono parecer sequencial e dispensa o encadeamento de `.then`.

Um arquivo JSON, porém, tem limites claros. Dois usuários gravando ao mesmo tempo podem corromper o conteúdo, não existe como consultar apenas parte dos dados, e o arquivo inteiro é relido a cada operação. Esses limites são o motivo para a aula seguinte.

### 🗄️ Banco de dados relacional (aula 7)

A aula 7 troca o arquivo por um **banco de dados MySQL**, e o modelo escolhido foi o de uma escola, com quatro tabelas e três relacionamentos.

```mermaid
erDiagram
    Professores ||--o{ Turmas : leciona
    Alunos ||--o{ Matriculas : possui
    Turmas ||--o{ Matriculas : recebe
    Professores {
        int id_professor PK
        text nome
        text especialidade
    }
    Alunos {
        int id_aluno PK
        text nome
    }
    Turmas {
        int id_turma PK
        text nome_disciplina
        int fk_id_professor FK
    }
    Matriculas {
        int fk_id_aluno PK
        int fk_id_turma PK
    }
```

Os conceitos de modelagem aparecem todos nesse pequeno esquema.

- **Chave primária com `AUTO_INCREMENT`.** Cada linha ganha um identificador único gerado pelo próprio banco, e o código nunca precisa inventá-lo.
- **Relacionamento um para muitos.** Uma turma tem exatamente um professor, representado pela chave estrangeira `fk_id_professor`, mas um professor pode lecionar várias turmas.
- **Relacionamento muitos para muitos.** Um aluno cursa várias turmas e uma turma tem vários alunos. Esse tipo de relação não cabe em uma coluna, e por isso existe a tabela associativa `Matriculas`, cuja **chave primária composta** (aluno e turma) impede a mesma matrícula de se repetir.
- **Integridade referencial.** As chaves estrangeiras garantem que não exista matrícula de um aluno inexistente nem turma de um professor que não foi cadastrado.

No servidor, a conexão é feita com **PDO**, a camada de acesso a bancos do PHP. A leitura usa `fetchAll(PDO::FETCH_ASSOC)`, que devolve cada linha como um array associativo, pronto para virar JSON. A escrita usa uma **consulta preparada**, e esse é o conceito de segurança mais importante da disciplina. O SQL é enviado com um marcador `?` no lugar do valor, e o dado do usuário viaja separado, de modo que nunca é interpretado como comando. Isso neutraliza a **injeção de SQL**, o ataque em que um texto como `x'); DROP TABLE Alunos; --` tentaria apagar uma tabela. Nos testes feitos para este README, esse texto foi gravado literalmente como o nome de um aluno, e a tabela permaneceu intacta.

### 🔐 Segurança, o que o semestre ensina e o que ainda falta

Cada etapa ensinou uma proteção e deixou outra por fazer, e vale deixar isso registrado.

| 🧭 Tema | ✅ O que o repositório já pratica | 🎯 O que falta em um sistema real |
|---|---|---|
| Senhas | Hash com `sha1` na aula 5 | Usar `password_hash` e `password_verify`, e nunca gravar senha em texto puro como no exercício da aula 5 |
| Validação | Conferência no JavaScript nas práticas | A validação no cliente melhora a experiência, mas só a do servidor protege, porque o JavaScript pode ser alterado pelo usuário |
| Injeção de SQL | Consulta preparada na aula 7 | Aplicar o mesmo cuidado em toda consulta que receba dados externos |
| CORS | `Access-Control-Allow-Origin: *` para estudo | Restringir à origem do front-end |
| Dados na tela | Renderização com `innerHTML` | Tratar texto vindo de usuários antes de inseri-lo na página, para evitar scripts injetados (XSS) |
| Credenciais | Conexão com o banco definida no código | Manter usuário e senha do banco fora do código e fora do versionamento, por exemplo em variáveis de ambiente |

### 🔄 O padrão que se repete na Revisão e nas Práticas

A revisão e as cinco práticas seguem um mesmo molde, e essa repetição foi proposital como treino. Cada uma tem uma **página de entrada**, com um formulário e uma validação em JavaScript, e uma **página de tabela**, gerada a partir de um array de objetos. Se a validação passa, o código navega para a tabela, e se falha, mostra um `alert`.

| 🧪 Atividade | 🔑 Regra de acesso | 📋 Colunas da tabela |
|---|---|---|
| Revisão | E-mail de administrador e maioridade calculada pelo ano de nascimento | Nome, idade, país e cidade |
| Prática 1 | E-mail de administrador e idade a partir de 18 | Nome, idade e país |
| Prática 2 | Nome, idade e senha iguais a valores fixos | Nome, idade e senha |
| Prática 3 | Nome, e-mail e senha iguais a valores fixos | Nome, e-mail e senha |
| Prática 4 | Idade a partir de 18 e senha fixa | Nome e idade |
| Prática 5 | Somente a senha fixa, com campo de data de nascimento | Nome, nascimento e e-mail |

Um detalhe conceitual aparece nessas validações. O valor de um campo é sempre texto, e `idade >= 18` funciona porque o JavaScript faz **coerção de tipos**, convertendo o texto em número durante a comparação. O mesmo vale para `==`, que converte os dois lados antes de comparar, enquanto `===` exigiria tipos iguais. A coerção é conveniente, e conhecê-la evita surpresas.

---

## 🧩 Arquitetura

O fluxo completo da aula 7 reúne as três camadas, cada uma com uma responsabilidade.

```mermaid
sequenceDiagram
    participant N as Navegador (HTML, CSS e JS)
    participant P as Servidor PHP (localhost 8000)
    participant B as MySQL (banco escola)
    N->>P: GET get-dados.php
    P->>B: SELECT dos alunos
    B-->>P: linhas da tabela
    P-->>N: dados em JSON
    N->>N: map, template literal e innerHTML
    N->>P: POST inserir-aluno.php com JSON
    P->>B: INSERT com consulta preparada
    P-->>N: resposta de sucesso em JSON
    N->>P: GET get-dados.php para recarregar a tabela
```

---

## 🔧 Parte Técnica

### 📄 Aula 1, formulário em HTML puro

```html
<h2>Você gosta mais de qual super heroi?</h2>
<select required>
    <option disabled selected>Selecione uma opção</option>
    <option>Superman</option>
    <option>Batman</option>
    <option>Homem-Aranha</option>
    <option>Capitão-America</option>
</select>
```

### 🎨 Aula 2, Flexbox, unidades relativas e gradiente

```css
body {
    background-image: linear-gradient(180deg, rgb(1, 69, 129), rgb(2, 30, 54) 100%);
    min-height: 100vh;
}

.grade { display: flex; justify-content: space-between; }

.card {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    height: 65vh;
    width: 20%;
    border: solid white;
    border-radius: 20px;
}
```

### ⚡ Aula 3, DOM, eventos e conversão de tipos

```javascript
botao.onclick = function(){
    const num1 = Number(numero_1.value)      // texto do campo vira número
    const num2 = Number(numero_2.value)
    const sinal = document.getElementById("calculadora").elements["sinal"].value

    switch(sinal){
        case "+": resultado.innerHTML = (num1 + num2); break
        case "-": resultado.innerHTML = (num1 - num2); break
        case "*": resultado.innerHTML = (num1 * num2); break
        case "/": resultado.innerHTML = (num1 / num2); break
    }
    caixa_resultado.classList.remove("escondido")   // o CSS decide como mostrar
}
```

O exercício do maior valor completa o ciclo com um botão **Limpar**, que usa `form.reset()` e devolve a classe `escondido` ao resultado.

### 🧩 Aula 4, dados em HTML com `map`, `join` e agrupamento

```javascript
function agrupar(lista, tamanho){
    let grupos = []
    for(let i = 0; i < lista.length; i += tamanho){
        grupos.push(lista.slice(i, i + tamanho))
    }
    return grupos
}

let grupos = agrupar(dados, 4)

let linhas = grupos.map(grupo => `
    <div class="grande">
        ${grupo.map(n => `
            <div class="card_1">
                <img src="${n.src}">
                <div class="card_2">
                    <h1>${n.nome}</h1>
                </div>
            </div>
        `).join("")}
    </div>
`).join("")

corpo.innerHTML = linhas
```

### 🔌 Aula 5, envio com `fetch` e recepção em PHP

```javascript
btnEnviar.onclick = function(){
    const data = { nome: inptNome.value, senha: inptSenha.value }

    fetch("http://localhost:8000", {
        method: "POST",
        headers: {'Content-Type': 'application/json'},
        body: JSON.stringify(data)
    }).then(response => response.json())
      .then(data => console.log('Success from PHP:', data))
}
```

```php
header("Access-Control-Allow-Origin: *");
header("Access-Control-Allow-Headers: *");

$jsonInput = file_get_contents('php://input');   // corpo bruto da requisição
$data = json_decode($jsonInput, true);           // texto vira array

$username = $data['nome'] ?? 'sem nome';         // valor padrão se o campo faltar
$password = $data['senha'] ?? 'sem senha';

$arrayData = [
    "timestamp" => date("Y-m-d H:i:s"),
    "username"  => $username,
    "password"  => sha1($password)               // a senha nunca é gravada em texto
];

file_put_contents('dados.json', json_encode($arrayData, JSON_PRETTY_PRINT));
```

O exercício da aula amplia o formulário para seis campos (nome, CPF, e-mail, telefone, nascimento e senha) e grava todos em `dados.json`.

### 🔁 Aula 6, preflight, acréscimo ao arquivo e `async/await`

```php
if($_SERVER['REQUEST_METHOD'] == 'OPTIONS') {    // pergunta prévia do navegador
    http_response_code(204);
    exit;
}

$dados = file_get_contents("cadastro-dados.json");
$lista = json_decode($dados, true);

$lista[] = $arrayData;                           // acrescenta ao fim da lista

file_put_contents('cadastro-dados.json', json_encode($lista, JSON_PRETTY_PRINT));
```

```javascript
async function carregar() {
    const r = await fetch("http://localhost:8000");
    const cadastros = await r.json();

    if(cadastros.length === 0){
        corpo.innerHTML = "<tr> <td colspan='3'>Sem dados salvos</td> </tr>";
        return;
    }

    corpo.innerHTML = cadastros.map(item => `
        <tr><td>${item.nome}</td><td>${item.idade}</td></tr>
    `).join("");
}
```

O exercício da aula 6 lê os dados gravados pelo exercício da aula 5, fechando o ciclo de gravar em uma página e exibir em outra.

### 🗄️ Aula 7, esquema relacional

```sql
CREATE TABLE Turmas (
    id_turma INTEGER PRIMARY KEY AUTO_INCREMENT,
    nome_disciplina TEXT NOT NULL,
    fk_id_professor INTEGER,
    FOREIGN KEY (fk_id_professor) REFERENCES Professores(id_professor)
);

CREATE TABLE Matriculas (
    fk_id_aluno INTEGER,
    fk_id_turma INTEGER,
    PRIMARY KEY (fk_id_aluno, fk_id_turma),
    FOREIGN KEY (fk_id_aluno) REFERENCES Alunos(id_aluno),
    FOREIGN KEY (fk_id_turma) REFERENCES Turmas(id_turma)
);
```

Os dados de teste cadastram 3 professores, 4 turmas, 4 alunos e 7 matrículas, e a junção das quatro tabelas devolve, por exemplo, cada aluno com suas disciplinas e o professor de cada uma.

### 🛡️ Aula 7, PDO e consulta preparada

```php
// leitura, sem dados externos no SQL
$pdo = new PDO("mysql:host=$host;dbname=$banco", $user, $senha);
$sql = $pdo->query("SELECT * FROM escola.Alunos;");
$dados = $sql->fetchAll(PDO::FETCH_ASSOC);
echo json_encode($dados);
```

```php
// escrita, com o valor do usuário separado do comando
$body = json_decode(file_get_contents("php://input"), true);
$sql  = $pdo->prepare("INSERT INTO Alunos(nome) VALUES (?)");
$sql->execute([$body["nome"]]);
echo json_encode(["success" => "success"]);
```

O front-end da aula carrega a lista ao abrir a página, envia o nome digitado com `POST` e chama `getData()` de novo ao receber a confirmação, o que atualiza a tabela sem recarregar a página. O exercício da aula 7 ainda é um esqueleto HTML, e a evolução dele é o próximo passo.

### ✅ Práticas, validação e navegação

```javascript
function testar(idade, senha){
    if(idade >= 18 && senha == devsenha){
        window.location.href = "../Pagina_2/tabela.html"   // acesso liberado
    } else{
        alert("invalido")
    }
}
```

---

## 📚 Glossário

| 🔤 Termo | 💡 Significado |
|---|---|
| **DOM** | Árvore de objetos que representa a página e que o JavaScript pode ler e alterar |
| **Evento** | Algo que acontece na página, como um clique, e que dispara uma função |
| **API** | Interface pela qual dois programas trocam dados sem depender da aparência |
| **JSON** | Formato de texto estruturado para trocar dados entre linguagens |
| **Promise** | Objeto que representa um resultado que ainda vai chegar |
| **CORS** | Regra do navegador sobre quais origens podem ler respostas de um servidor |
| **Preflight** | Requisição `OPTIONS` que o navegador faz antes de enviar um `POST` entre origens diferentes |
| **CRUD** | Criar, ler, atualizar e apagar, as quatro operações básicas sobre dados |
| **Chave primária** | Coluna que identifica uma linha de forma única |
| **Chave estrangeira** | Coluna que aponta para a chave primária de outra tabela |
| **Tabela associativa** | Tabela que resolve um relacionamento muitos para muitos |
| **Consulta preparada** | SQL enviado com marcadores, com os dados do usuário separados do comando |
| **Hash** | Resumo irreversível de um texto, usado para guardar senhas |
| **XSS** | Ataque que injeta um script em uma página por meio de texto não tratado |

---

## ✅ Conferências Realizadas

Os backends em PHP e o banco foram executados em cópias do repositório, com credenciais de teste, durante a escrita deste README. Os front-ends não foram abertos em navegador, e foram conferidos pela leitura do código.

| 🔍 O que foi conferido | 📋 Resultado |
|---|---|
| Aula 5, envio de nome e senha | O servidor responde em JSON e grava o hash SHA-1 correspondente à senha enviada |
| Aula 5, segundo envio | O novo registro **sobrescreve** o anterior, e o arquivo guarda apenas um |
| Aula 5, exercício | Grava os seis campos, com a senha em texto puro |
| Aula 6, cadastro | O arquivo passa de 57 para 58 registros, e `get-dados.php` devolve a lista completa |
| Aula 6, preflight | A requisição `OPTIONS` responde `204` e o cabeçalho CORS está presente |
| Aula 6, exercício | A leitura devolve o `dados.json` com `Content-Type` de JSON |
| Aula 7, banco | 3 professores, 4 alunos, 4 turmas, 7 matrículas e 3 chaves estrangeiras, com a junção entre as quatro tabelas funcionando |
| Aula 7, endpoints | A leitura devolve os alunos em JSON, a escrita insere um novo e o `OPTIONS` responde `200` |
| Aula 7, segurança | Um texto de injeção de SQL é gravado literalmente como nome, e a tabela permanece intacta |

---

## 📁 Estrutura do Repositório

```text
Programacao_web_PUC/
├── aula_1/
│   └── pagina.html                    # Formulário em HTML puro
├── aula_2/
│   ├── aula/                          # Exemplos de CSS em sala
│   └── Exercicio/
│       ├── pagina_1/                  # Página estilizada
│       ├── pagina_2/                  # Coleção de quadrinhos com Flexbox
│       └── pagina_3/                  # Tabela estilizada
├── aula_3/
│   ├── aula/                          # Login com validação e navegação
│   └── Exercicio/
│       ├── pagina_inicial/            # Navegação entre páginas
│       ├── calculadora/               # Calculadora com switch
│       └── maior_valor/               # Comparador com mostrar e esconder
├── aula_4/
│   ├── aula/                          # Tabelas geradas a partir de dados
│   └── exercicio/
│       ├── pagina_inicial/
│       ├── pagina_cards/              # Cartões com agrupamento
│       └── pagina_tabela/             # Tabela dinâmica
├── aula_5/
│   ├── aula/
│   │   ├── frontend/                  # Formulário com fetch
│   │   └── backend/                   # PHP, JSON e hash de senha
│   └── exercicio/
│       ├── frontend/                  # Cadastro com seis campos
│       └── backend/
├── aula_6/
│   ├── aula/
│   │   ├── frontend/                  # Cadastro e tabela
│   │   └── backend/                   # cadastro-dados.php e get-dados.php
│   └── exercicio/
│       ├── frontend/                  # Leitura com async/await
│       └── backend/
├── aula_7/
│   ├── aula/
│   │   ├── dados/                     # CreatesEscola-2.sql e InsertsEscola-2.sql
│   │   ├── backend/                   # PHP com PDO e MySQL
│   │   └── frontend/                  # Tabela de alunos e formulário
│   └── exercicio/                     # Esqueleto HTML
├── Revisao/
│   ├── Aula/                          # Exemplos de revisão
│   └── Exercicio/                     # pagina_1 (entrada) e pagina_2 (tabela)
├── Praticas/
│   ├── Pratica_1/                     # Entrada com validação e tabela
│   ├── Pratica_2/
│   ├── Pratica_3/
│   ├── Pratica_4/
│   └── Pratica_5/
└── README.md
```

---

## 🚀 Como Executar

### 🧱 Aulas 1 a 4, Revisão e Práticas

Esses projetos só usam o navegador, e basta abrir o arquivo `.html` de entrada de cada pasta.

```bash
git clone https://github.com/ViniNovack/Programacao_web_PUC.git

# Exemplo, abra no navegador
# aula_3/Exercicio/calculadora/index.html
```

### 🔌 Aulas 5 e 6, com servidor PHP

O front-end e o servidor ficam em origens diferentes, então os dois precisam estar ativos. Em um terminal, inicie o servidor dentro da pasta `backend` da atividade, na porta 8000, que é a usada pelo JavaScript.

```bash
cd aula_6/aula/backend
php -S localhost:8000
```

Depois abra o `index.html` da pasta `frontend` correspondente no navegador. Os arquivos `.json` funcionam como banco de dados e precisam de permissão de escrita.

### 🗄️ Aula 7, com MySQL

É necessário ter o PHP com a extensão `pdo_mysql` habilitada e um servidor MySQL. O script `CreatesEscola-2.sql` cria o schema `escola`, mas não o seleciona, então pela linha de comando o banco é criado antes e o script roda com `--force`, o que ignora o aviso esperado de banco já existente.

```bash
mysql -u SEU_USUARIO -p -e "CREATE DATABASE IF NOT EXISTS escola;"
mysql -u SEU_USUARIO -p --force escola < aula_7/aula/dados/CreatesEscola-2.sql
mysql -u SEU_USUARIO -p escola < aula_7/aula/dados/InsertsEscola-2.sql
```

Em seguida, configure o usuário e a senha do seu MySQL local nas variáveis de conexão dos dois arquivos PHP, sem enviá-los ao GitHub, e inicie o servidor.

```bash
cd aula_7/aula/backend
php -S localhost:8000
```

Por fim, abra o `index.html` de `aula_7/aula/frontend` no navegador.

---

## ⏳ Evolução do Projeto

O histórico de commits mostra o ritmo do semestre, com uma etapa nova a cada semana.

| 📅 Data | 🚩 Marco |
|---|---|
| 03/08/2026 | Primeiro commit e aula 1, o formulário em HTML |
| 10 a 12/08/2026 | Aula 2, CSS e Flexbox |
| 17 e 18/08/2026 | Aula 3, JavaScript e DOM |
| 24/08/2026 | Aula 4, dados dinâmicos com `map` |
| 31/08/2026 | Aula 5, primeiro servidor PHP |
| 14/09/2026 | Aula 6, persistência em arquivo JSON |
| 21/09/2026 | Revisão dos conceitos |
| 24 a 28/09/2026 | Práticas 1 a 5 |
| 26/10/2026 | Aula 7, banco de dados MySQL com PDO |

---

## 🔬 Observações Técnicas

Algumas características do código merecem registro, porque ajudam a entender o que já funciona e o que pode evoluir.

- **Marcação tolerada pelo navegador.** Quatro páginas usam `<dev>` no lugar de `<div>`. O navegador trata a tag desconhecida como um elemento genérico, então o CSS continua valendo, mas a semântica se perde. Algumas tabelas também fecham uma célula `<td>` com `</th>`.
- **Elementos com `id` viram variáveis globais.** Na Prática 3, `verificar.onclick` funciona sem declaração porque o navegador expõe cada elemento com `id` como uma variável global, e a constante declarada no arquivo (`Uverificar`) fica sem uso.
- **Aula 5 sobrescreve.** O `file_put_contents` grava só o último registro, o que foi resolvido na aula 6 com o acréscimo à lista.
- **Atribuição de eventos.** O repositório usa `onclick` por toda parte, e o `addEventListener` é a evolução natural, porque permite vários ouvintes no mesmo evento.
- **Comparações.** O uso de `==` com texto e número funciona por coerção, e `===` torna a intenção mais explícita.

---

## 👥 Autor

<div align="center">

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/ViniNovack">
        <img src="https://github.com/ViniNovack.png" width="100px" style="border-radius: 50%;" alt="ViniNovack"/>
        <br/>
        <sub><b>Vinícius Jimenez Novack</b></sub>
      </a>
      <br/>
      <a href="https://github.com/ViniNovack">
        <img src="https://img.shields.io/badge/ViniNovack-181717?style=flat-square&logo=github&logoColor=white"/>
      </a>
    </td>
  </tr>
</table>

*Feito com muita dedicação ⚙️*

</div>
