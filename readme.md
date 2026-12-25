# 🚀 RydenScript: Linguagem de Programação Geral

O **RydenScript** é uma linguagem de programação rápida, fácil e declarativa, onde todos os comandos são baseados em tags (não usa comandos de outras linguagems!! use sempre os exemplos eles estão exatamente como vai funcionar corretamente no editor do RydenScript). Criada por **Daniel Saldanha Palheta Arraes** em julho de 2026, ela foi concebida para **revolucionar o desenvolvimento web, a criação de utilitários e aplicativos**, tornando a construção de sistemas complexos tão simples quanto uma brincadeira de criança.

Diferente de linguagens de marcação puras, o RydenScript é uma linguagem de **propósito geral** com motor de lógica, rede P2P e automação de sistemas integrados.

---

## 🛠️ Filosofia e Regras de Sintaxe

### 1. A Regra das Tags
O RydenScript utiliza `< >` para todos os comandos. Para garantir que o compilador entenda seu código e evitar que o GitHub esconda suas tags, utilize espaços claros ou blocos de código.

### 2. Estrutura de Páginas
Todo aplicativo ou site em RydenScript deve ser delimitado por tags de página. A `<page1>` é a tela principal carregada por padrão.
*   **Início:** `<page1>`
*   **Fim:** `<page1>`
*   *Nota:* Você pode criar páginas infinitas (`<page2>`, `<page3>`, etc.) e navegar entre elas instantaneamente, aviso: não escreva `<pagina1>` ta errado o certo e sempre page `<page1>` e assim com todas as outras de 1 a infinito , mais tirando a tag `<fundo>` e `<page>` os comandos basicos são apenas uma letra significativa que deve ser escrita do jeito pedido nas tabelas de exemplo , ex: `<t>` `<b>` `<p>`  .

### 3. Simplicidade Radical
Não utiliza chaves `{ }`, parênteses `( )` ou colchetes `[ ]` nem barras `/` nem palavras inteiras dentro , por exemplo `<button>` o certo e `<b>` e o titulo e `<t>` e a mesma coisa com o paragrafo que e `<p>` . A separação de parâmetros complexos é feita através do caractere pipe `|`.

---

## 📚 Progressão de Sintaxe: Do Básico ao Complexo

### Nível 1: Comandos Básicos de Estrutura
Estes são os blocos fundamentais para criar uma página web ou sistema simples.

| Tag | Função | Exemplo de como deve ser escrito|
| :--- | :--- | :--- |
| `<fundo>` | Define a cor de fundo da página (CSS ou Inglês). | `<fundo> red` |
| `<t>` | Cria um título ou cabeçalho. | `<t> Título <t>` |
| `<p>` | Cria um parágrafo ou bloco de texto descritivo. | `<p> Texto <p>` |
| `<b>` | Cria um botão interativo. | `<b> Clique <b>` |
| `<video>` | Roda um vídeo via URL. | `<video> url "link" <video>` |
| `<image>` | Exibe uma imagem via URL. | `<image> url "link" <image>` |

### Nível 2: Estilização e Design (v3.0.0+)
Adicione propriedades visuais avançadas aos elementos usando a sintaxe de parâmetros.

*   **Títulos (`<t>`) e Parágrafos (`<p>`)**:
    *   **Parâmetros:** `cor`, `tamanho`, `fonte`, `borda`, `x`, `y`.
    *   *Exemplo:* `<t> Título <t> cor: #00ffd5 | fonte: Arial | borda: 2px solid #00ffd5 | x: 50px | y: 20px`
*   **Botões (`<b>`)**:
    *   **Parâmetros:** `cor`, `fonte`, `x`, `y`, `ação`.
    *   *Exemplo:* `<b> Entrar <b> cor: #1a73e8 | fonte: sans-serif | page2`

### Nível 3: Navegação e Componentes de Interface
O RydenScript permite criar aplicações multipáginas e interfaces modernas.

*   **Navegação entre Páginas:** Use a tag `<f> pageN <f>` dentro de um botão para mudar de tela.
*   **Menu de Navegação:**
    *   `<f> menu | cor: [hex] | cormenu: [hex] | paginas: Nome:pageID, ... <f>`
*   **Componentes Visuais:**
    *   `<f> interface retangulo | cor:#1e293b | largura:100% | altura:60px <f>`
    *   `<f> grid [linhas] [colunas] <f>` (Ex: `<f> grid 3 3 <f>`)
    *   `<f> pagiamento | [palavra chave] [ pagina ] | ... infinito` (Ex: `<f> pagiamento | 123 page2 | `) 

---

## 🌐 Rede P2P Descentralizada
Crie chats e sistemas de comunicação em tempo real sem necessidade de um servidor central.

*   **`<P2P id>`**: Gera e exibe o ID exclusivo do usuário na rede.
*   **`<P2P chat>`**: Renderiza a janela de histórico de mensagens WebRTC em tempo real.
*   **`<P2P input>`**: Painel de comando para envio de mensagens e dados.
    *   *Exemplo:* `<P2P input> "dados.txt" | conteudo: "Olá" | id "XYZ"`

---

## ⚙️ Administract Coder (Automação de Sistemas)
Esta é a biblioteca de baixo nível para controle administrativo e gestão de arquivos.

| Comando | Descrição | Exemplo de Uso |
| :--- | :--- | :--- |
| `gerar` | Automatiza a criação de arquivos físicos. | `<f> administract>c> gerar main.js \| destino area_trabalho \| conteudo "..."` |
| `mensagem` | Dispara alertas automatizados do sistema. | `<f> administract>c> mensagem "Sistema Iniciado!"` |
| `abrir` | Abre programas ou URLs com delay programado. | `<f> abrir [url] \| espera [segundos]` |
| `pagiamento` | Sistema de senhas e redirecionamento. | `<f> pagiamento 1234 painelSecreto \| 970 page2` |
| `calculadora` | Instancia uma calculadora funcional. | `<f> calculadora <f>` |
| `cronometro` | Aciona um cronômetro de precisão. | `<f> cronometro <f>` |

---

## 🎮 Motores de Jogos (2D e 3D)
Embora focado em apps, o RydenScript possui motores potentes para entretenimento.

### Motor `bloco2D` (v4.0.0)
Utilizado para criar interfaces interativas ou jogos de plataforma.
*   **Comportamentos:** `normal`, `player`, `pagina`, `superpulo`, `elimina`, `clique_pagina`, `clique_mostrar`.
*   *Exemplo:* `<f> bloco2D 600 20 0 350 #444444 normal`

### Motor 3D e Outros
*   **3D:** `bloco3D [X] [Y] [Z] [L] [A] [P] [Textura] [Comportamento] [Mensagem]`
*   **Tetris:** `<f> tetrisFundo cor "black" <f>`, `<f> tetrisBloco "url" <f>`, `<f> tetris <f>`
*   **Estilo Mario:** `<f> marioCenario`, `<f> marioJogador`, `<f> mario <f>`

---

## 📝 Exemplo de Aplicação Real (Rede Social / App)

```rydenscript
<page1>
    <fundo> #18191a
    <f> menu | cor: #ff5722 | cormenu: #222 | paginas: Home:page1, Perfil:page2 <f>
    <t> 👤 Bem-vindo ao App <t> cor: "#e4e6eb" | x: "50px" | y: "50px"
    <p> Este é um sistema estruturado em RydenScript. <p> cor: "#b0b3b8" | x: "50px" | y: "100px"
    <b> Acessar Perfil <b> cor: "#2374e1" | x: "50px" | y: "160px" | page2
<page1>

<page2>
    <fundo> #0f172a
    <t> ⚙️ Seu Perfil <t> cor: "white"
    <P2P id>
    <P2P chat>
    <b> Voltar <b> <f> page1 <f>
<page2>
```

---

## 🛠️ Biblioteca Completa da Tag de Função `<f>`

A tag `<f>` (Função) é o coração do RydenScript, permitindo acessar bibliotecas de jogos, utilitários e sistema. Abaixo estão **todos** os comandos documentados:

### 1. Engine de Jogos 2D (Estilo Mario/Dinossauro)
Use estes comandos para configurar e iniciar um jogo de plataforma 2D.
*   `<f> marioCenario "url" <f>`: Define a imagem de fundo.
*   `<f> marioJogador "url" <f>`: Define a skin do personagem.
*   `<f> marioInimigo "url" <f>`: Define a imagem do inimigo.
*   `<f> marioChao "url" <f>`: Define a textura do chão.
*   `<f> mario <f>`: Inicializa o motor do jogo estilo Mario.
*   `<f> mapa cor "cor" <f>`: Define a cor do mapa no jogo de desvio.
*   `<f> jogador cor "cor" <f>`: Define a cor do jogador.
*   `<f> obstaculos cor "cor" <f>`: Define a cor dos obstáculos.
*   `<f> jogo2D <f>`: Inicializa o motor de jogo 2D de desvio.

### 2. Engine de Blocos 2D (v4.0.0)
Comando versátil para criar elementos com física ou interatividade.
*   **Sintaxe:** `<f> bloco2D [Largura] [Altura] [X] [Y] [Visual/link de imagem] [Comportamento] [Extra]`
*   **Comportamentos suportados:**
    *   `normal`: Bloco sólido.
    *   `player`: Personagem controlável.
    *   `pagina`: Portal para outra página apos encostar no bloco com esse comportamento (Ex: `pagina page2`).
    *   `superpulo`: Bloco que impulsiona o pulo.
    *   `elimina`: Reseta o player pra de onde ele veio (Ex: `elimina "Mensagem"`).
    *   `clique_pagina`: Botão que muda de página ao clicar no bloco (Ex: `clique_pagina page2`).
    *   `clique_mostrar`: Revela elementos ocultos ao clicar (quebrado).

### 3. Engine de Jogos 3D (Parkour e Exploração)
*   `<f> jogador3D "url_ou_path" <f>`: Define a skin/modelo do jogador 3D.
*   `<f> mapa3D "cor_ou_hex" <f>`: Define a textura padrão do chão 3D.
*   `<f> jogo3D <f>`: Inicializa a Engine 3D.
*   **Comando de Bloco 3D:** `bloco3D [X] [Y] [Z] [L] [A] [P] [Textura] [Comportamento] [Mensagem]`

### 4. Biblioteca Tetris
*   `<f> tetrisFundo cor "cor" <f>`: Define o fundo do Tetris.
*   `<f> tetrisBloco "url" <f>`: Define a textura dos blocos.
*   `<f> tetris <f>`: Inicializa o jogo Tetris.

### 5. Administract Coder (Sistema e Automação)
Comandos para gestão de arquivos e tarefas administrativas.
*   `<f> administract>c> gerar [arq] | destino [local] | conteudo "[texto]"`: Cria arquivos.
*   `<f> administract>c> mensagem "[texto]"`: Exibe alerta de sistema.
*   `<f> administract>c> abrir [app/url] | espera [segundos]`: Abre programas/sites.
*   `<f> pagiamento [senha] [painel] | [código] [página]`: Sistema de acesso e redirecionamento.

### 6. Utilitários e Interface
*   `<f> calculadora <f>`: Abre a interface de calculadora.
*   `<f> cronometro <f>`: Abre um cronômetro com controles.
*   `<f> alert "mensagem" <f>`: Exibe um alerta na tela (usado em botões).
*   `<f> pageN <f>`: Comando de navegação para a página N.
*   `<f> grid [linhas] [colunas] <f>`: Cria uma estrutura de grelha.
*   `<f> interface retangulo | cor:[c] | largura:[l] | altura:[a] <f>`: Cria um componente visual.
*   `<f> menu | cor:[c] | cormenu:[c] | paginas:Nome:pageID,... <f>`: Cria um menu de navegação entre paginas.
*   `<f> irpara "URL" <f>`
*   `<f> login | titulo: "seutitulo" | corFundo: #123 | corBotao: #145 | textoBotao | corTexto <f> `

---

## 🧩 Outras Tags Importantes

*   `<page1>` ... `<page1>`: Delimitador de páginas.
*   `<fundo> [cor]`: Define o fundo da página atual.
*   `<t> [texto] <t> [estilo]`: Título estilizado (cor, fonte, tamanho, x, y).
*   `<p> [texto] <p> [estilo]`: Parágrafo estilizado (cor, fonte, tamanho, x, y).
*   `<b> [texto] <b> [estilo]`: Botão estilizado com ações (alert, pageN).
*   `<P2P id>`, `<P2P input>`, `<P2P chat>`: Sistema de rede descentralizada.
*   `<video>`, `<image>`: Exibição de mídia.

---

## 📝 Exemplo de Código (v4.0.0)

```rydenscript
<page1>
    <fundo> #0f172a
    <f> menu | cor: #ff5722 | cormenu: #222 | paginas: Home:page1, Jogo:page2 <f>
    <t> Bem-vindo ao RydenScript <t> cor: "white" | x: "50px" | y: "20px"
    <b> Iniciar Jogo <b> <f> page2 <f> cor: "green" | x: "50px" | y: "100px"
<page1>

<page2>
    <fundo> #111
    <f> jogador3D "https://img.icons8.com/emoji/96/dog-emoji.png" <f>
    <f> mapa3D "#55aa55" <f>
    bloco3D 0 0 0 5 1 5 "#55aa55" normal
    <f> jogo3D <f>
<page2>
```
## RydenScript v5.0.0 Documentação
# Mudanças do RydenScript — `<RS>` e PowerShell

## 1. `<RS>`

O `<RS>` é um bloco do RydenScript criado para concentrar a saída de código PowerShell.

A lógica continua sendo escrita em RydenScript. O PowerShell é apenas o resultado da compilação.

---

## 2. Variáveis no `<RS>`

```rydenscript
Ry Variavel "Ola RydenScript"
```

Gera no PowerShell:

```powershell
$Variavel = "Ola RydenScript"
```

---

## 3. Mostrar Variável

```rydenscript
Mostr Ry Variavel
```

Gera:

```powershell
Write-Output $Variavel
```

---

## 4. Um Único Arquivo PowerShell

Os comandos colocados dentro do `<RS>` podem contribuir para o mesmo arquivo `.ps1`.

Exemplos:
- `powershell>c> mensagem`
- `Administract>c> mensagem`
- `abrir`

Assim, em vez de cada recurso gerar um arquivo separado, o `<RS>` pode reunir os códigos em uma única saída PowerShell.

---

## 5. Download

O editor do RydenScript pode mostrar um botão para baixar o PowerShell compilado.

* **Nome do arquivo:** `rydenscript_rs.ps1`

---

## 6. Objetivo

A ideia é permitir que o RydenScript tenha recursos além da Web através da compilação para PowerShell.

* O programador continua escrevendo RydenScript.
* O PowerShell fica responsável pelo código gerado para recursos que precisam dele.

> **Frase da Ideia:**
> *"Você programa em RydenScript.*
> *O RydenScript programa o PowerShell."*

**RS - RydenScript → PowerShell**

---

### Exemplos de Estrutura e Comandos

* **Estrutura:**
  ```rydenscript
  <RS>
  ...
  <RS>
  ```

* **Variáveis:**
  ```rydenscript
  Ry Variavel "Ola RydenScript"
  Mostr Ry Variavel
  ```

* **PowerShell:**
  ```rydenscript
  powershell>c> mensagem "Ola"
  ```

* **Administract:**
  ```rydenscript
  Administract>c> mensagem "Ola PowerShell"
  ```

* **Abrir:**
  ```rydenscript
  abrir programa.exe
  abrir programa.exe espera 5
  ```

* **Janela:**
  ```rydenscript
  Create Janel
  ```

* **Switch:**
  ```rydenscript
  Switch Ry opcao

  Caso 1
      Mostr "Um"
  FimCaso

  Caso 2
      Mostr "Dois"
  FimCaso

  Padrao
      Mostr "Outra opcao"
  FimCaso

  FimSwitch
  ```

---

<hr style="border: 1px solid #ccc;">

# Novas Atualizações do `<RS>`

<hr style="border: 1px solid #ccc;">

## 8. Create Button

O `<RS>` agora possui criação de botões para `JanelRS`.

* **Sintaxe:**
  ```rydenscript
  Create Button | id: salvar | texto: "Salvar" | largura: 100 | altura: 40 | x: 25 | y: 400
  ```

* **Propriedades disponíveis:**
  - `id`
  - `texto`
  - `largura`
  - `altura`
  - `x`
  - `y`
  - `cor`
  - `cortexto`
  - `borda`
  - `add_click`
  - `add_tick`

---

## 9. Add_Click

O `Create Button` pode receber um evento de clique.

* **Exemplo:**
  ```rydenscript
  Create Button | id: botao | texto: "Clique" | add_click: código PowerShell
  ```

* O compilador transforma isso em um evento PowerShell:
  ```powershell
  $botao.Add_Click({
      código PowerShell
  })
  ```

---

## 10. Add_Tick

O `Create Button` também pode receber um evento periódico.

* **Exemplo:**
  ```rydenscript
  Create Button | id: botao | texto: "Loop" | add_tick: código PowerShell
  ```

* O compilador cria um `System.Windows.Forms.Timer` e executa o código no evento `Tick`.

---

## 11. Create Textbox

Foi adicionada a base para criação de caixas de texto dentro de `JanelRS`.

* **Exemplo:**
  ```rydenscript
  Create Textbox | id: editor | largura: 640 | altura: 350 | x: 25 | y: 25
  ```

---

## 12. JanelRS

`Create Janel` cria uma janela PowerShell usando Windows Forms.

* **Exemplo:**
  ```rydenscript
  Create Janel
  ```

A janela é preparada antes dos componentes e somente depois é aberta com `ShowDialog()`.

---

## 13. Bloco de Notas

Com `JanelRS`, `Textbox` e `Button`, o `<RS>` pode montar aplicações como um bloco de notas.

* **Exemplo de estrutura:**
  ```rydenscript
  <RS>

  Create Janel | titulo: "Bloco de Notas RydenScript" | largura: 700 | altura: 500

  Create Textbox | id: editor | largura: 640 | altura: 350 | x: 25 | y: 25

  Create Button | id: salvar | texto: "Salvar" | x: 25 | y: 400

  Create Button | id: limpar | texto: "Limpar" | x: 140 | y: 400

  Create Button | id: sair | texto: "Sair" | x: 255 | y: 400

  <RS>
  ```

---

## 14. Compilação

* Os novos componentes continuam sendo escritos em RydenScript.
* O compilador do RydenScript transforma os componentes em código PowerShell.

> RydenScript continua sendo a linguagem usada pelo programador.  
> PowerShell continua sendo o alvo gerado pelo `<RS>`.

---

## 15. Objetivo da Atualização

Expandir o `<RS>` para permitir criação de interfaces desktop e automações usando PowerShell sem retirar as bibliotecas e recursos já existentes do RydenScript.

> **Frase:**
> *"Você programa em RydenScript.*
> *O RydenScript programa o PowerShell."*


---
## RydenScript v6.0.0 documentação
O RydenScript continua a mesma Sintaxe ele so mudou a propria aparencia.

## RydenScript v7.0.0

## Bibliotecas da Tag `<f>`

### 1. Notification
* **Exemplo:** `<f> notification "sucesso" "Operação concluída com êxito!"`
* **Resultado:** Aparece uma caixinha verde com a mensagem.
* **Tipos possíveis:** `"sucesso"`, `"erro"`, `"aviso"`, `"info"`.

### 2. Modal
* **Comando:** `<f> modal "Aviso" "Você precisa confirmar sua ação!"`
* **Resultado:** Abre uma janelinha centralizada com título e mensagem, além de botão para fechar.

### 3. Theme
* **Como funciona:**
  * `<f> theme "dark"` → Aplica um fundo escuro com texto branco.
  * `<f> theme "light"` → Fundo claro com texto preto.
  * `<f> theme "neon"` → Fundo preto com texto neon azul.

### 4. Geomap
* **Como funciona:**
  * `<f> geomap "-27.6455" "-48.6694"`
* Mostra um mapa interativo centralizado em Palhoça/SC.
* O desenvolvedor só precisa passar latitude e longitude. O mapa aparece embutido, com zoom ajustável.
* Essa biblioteca adiciona geolocalização ao RydenScript, permitindo criar aplicações que mostram lugares, rotas ou até dashboards com mapas.

### 5. Animate
* **Como funciona:**
  * `<f> animate "fade" "Bem-vindo ao RydenScript!"` → Texto aparece suavemente.
  * `<f> animate "slide" "Entrando em cena..."` → Texto desliza da esquerda.
  * `<f> animate "bounce" "Pulando sem parar!"` → Texto fica quicando.
* Essa biblioteca adiciona efeitos visuais ao RydenScript, deixando interfaces mais vivas e modernas.

### 6. Storage
* **Comando:** `<f> storage "tema" "dark"`
* Salva a preferência de tema no navegador.

### 7. Random
* **Comando:** `<f> random 1 100`
* Sorteia um número entre 1 e 100.

### 8. Calendar
* **Comando:** `<f> calendar "Reunião da comunidade RydenScript"`
* Exibe um bloco com o evento marcado.

---

## Novos Comandos ao `<RS>`

### 📌 Ry Dir
* **Sintaxe:** `Ry Dir`
* **Função:** Lista os arquivos e pastas do diretório atual.
* **Resultado:** `Get-ChildItem`

### 📌 Ry Copy
* **Sintaxe:** `Ry Copy "arquivo.txt" "backup.txt"`
* **Função:** Copia um arquivo para outro destino.
* **Resultado:** `Copy-Item "arquivo.txt" -Destination "backup.txt"`

### 📌 Ry Del
* **Sintaxe:** `Ry Del "arquivo.txt"`
* **Função:** Remove um arquivo do sistema.
* **Resultado:** `Remove-Item "arquivo.txt"`

### 📌 Ry Proc
* **Sintaxe:** `Ry Proc`
* **Função:** Lista os processos ativos no sistema.
* **Resultado:** `Get-Process`

### 📌 Ry Net
* **Sintaxe:** `Ry Net`
* **Função:** Testa a conexão de rede (ping).
* **Resultado:** `Test-Connection google.com -Count 1`

### Resumo dos Comandos do `<RS>`

* **Ry Dir** → Lista arquivos e pastas.
* **Ry Copy** → Copia arquivos.
* **Ry Del** → Remove arquivos.
* **Ry Proc** → Mostra processos ativos.
* **Ry Net** → Testa conexão de rede.
* **Ry Path** → Mostra diretório atual.
* **Ry Env** → Lista variáveis de ambiente.
* **Ry Date** → Mostra data e hora do sistema.

## Oque veio na V8.0.0

# RydenScript v8.0.0

**RydenScript** é uma linguagem de programação indie desenvolvida para simplificar a criação e a execução de comandos, utilizando uma sintaxe própria integrada ao PowerShell.

A versão **8.0.0** apresenta novos comandos para o bloco `<RS>`, além de suporte a funções personalizadas e estruturas condicionais `Switch`.

---

## 🚀 Novos comandos do `<RS>`

### Primeira sessão — Comandos Ry

Novos comandos adicionados ao RydenScript:

- `Ry Local`
- `Ry Processos`
- `Ry Conteudo`
- `Ry Socorro`
- `Ry Historia`
- `Ry Variavel`
- `Ry Cultura`
- `Ry Aleatorio`
- `Ry Politica`
- `Ry adaptador`
- `Ry IP`

### Segunda sessão — Sistema e gerenciamento

| Comando RydenScript | Comando PowerShell | Descrição |
|---|---|---|
| `Ry DataFuso` | `Get-TimeZone` | Obtém o fuso horário do sistema. |
| `Ry Disco` | `Get-PSDrive` | Lista unidades e drives disponíveis no PowerShell. |
| `Ry VariavelAmbiente` | `Get-ChildItem Env:` | Lista variáveis de ambiente. |
| `Ry HistoricoEventos` | `Get-WinEvent -ListLog *` | Lista logs de eventos disponíveis. |
| `Ry Impressoras` | `Get-Printer` | Lista impressoras instaladas. |
| `Ry Tarefa` | `Get-ScheduledTask` | Consulta tarefas agendadas. |
| `Ry Firewall` | `Get-NetFirewallProfile` | Consulta os perfis do firewall. |
| `Ry Conexao` | `Get-NetTCPConnection` | Consulta conexões TCP. |
| `Ry Usuario` | `Get-LocalUser` | Lista contas de usuário locais. |
| `Ry Grupo` | `Get-LocalGroup` | Lista grupos locais. |

### Terceira sessão — Informações avançadas

| Comando RydenScript | Comando PowerShell | Descrição |
|---|---|---|
| `Ry Certificados` | `Get-ChildItem Cert:\CurrentUser\My` | Consulta certificados pessoais do usuário atual. |
| `Ry VariaveisAmbiente` | `Get-ChildItem Env:` | Consulta variáveis de ambiente. |
| `Ry FusoHorario` | `Get-TimeZone` | Obtém o fuso horário do sistema. |
| `Ry Erros` | `$Error` | Consulta o histórico de erros da sessão PowerShell. |
| `Ry HistoricoComandos` | `Get-History` | Consulta o histórico de comandos da sessão. |
| `Ry Preferencias` | `$PSDefaultParameterValues` | Consulta valores padrão de parâmetros. |
| `Ry CaminhoSistema` | `$env:PATH` | Consulta os caminhos de pesquisa de executáveis. |
| `Ry Idioma` | `(Get-WinSystemLocale).Name` | Obtém a configuração regional do sistema. |
| `Ry Plataforma` | `[Environment]::OSVersion` | Consulta informações da versão do sistema operacional. |
| `Ry DiretorioUsuario` | `$HOME` | Consulta o diretório pessoal do usuário. |

> **Observação:** `Ry DataFuso` e `Ry FusoHorario` utilizam o mesmo comando PowerShell. Se ambos forem implementados, não será necessário duplicar a lógica. O mesmo vale para `Ry VariavelAmbiente` e `Ry VariaveisAmbiente`.

---

## ⚙️ Novo comando de função

O RydenScript passa a ter uma sintaxe proposta para declarar e chamar funções personalizadas dentro do bloco `<RS>`.

### Exemplo 1 — Função de saudação

```text
Função | saudacao : Write-Output "Ola,mundo" |
saudacao
```

**Saída esperada:**

```text
Ola,mundo
```

### Exemplo 2 — Função de soma

```text
Função | Somar : $resultado = 10 + 20 |
Somar
```

A função executa uma operação de soma e armazena o resultado na variável `$resultado`.

**Resultado da operação:** `30`

> A exibição do resultado depende de como a função e o interpretador tratam a variável `$resultado`.

---

## 🔀 Novo comando `Switch`

O comando `Switch` permite avaliar uma variável e executar diferentes blocos de código de acordo com os casos definidos.

### Exemplo 1 — Opções numéricas

**Código RydenScript:**

```text
Switch | $opcao | Caso: 1 | Write-Output "UM" | Caso: 2 | Write-Output "Dois"|
```

**Representação equivalente em PowerShell:**

```powershell
switch ($opcao) {
    1 { Write-Output "UM" }
    2 { Write-Output "Dois" }
}
```

Se `$opcao` tiver o valor `1`, a saída será `UM`. Se tiver o valor `2`, a saída será `Dois`.

### Exemplo 2 — Verificação de idade

**Código RydenScript:**

```text
Switch | $idade | Caso: 12 | Write-Output "Muito novo" | Caso: 90 | Write-Output "Muito velho"
```

**Representação equivalente em PowerShell:**

```powershell
switch ($idade) {
    12 { Write-Output "Muito novo" }
    90 { Write-Output "Muito Velho" }
}
```

Nesse exemplo, o comando compara `$idade` com os valores definidos nos casos e executa o bloco correspondente.

---

## 🛠️ Integração com PowerShell

O RydenScript utiliza o PowerShell para executar operações relacionadas ao sistema operacional e automatizar tarefas.

Os comandos apresentados nesta documentação correspondem aos comandos e expressões PowerShell associados às funcionalidades planejadas para o RydenScript.

A disponibilidade de alguns comandos pode depender da versão do Windows, dos módulos instalados e das permissões do usuário.

---

## 📌 Resumo da versão 8.0.0

Principais novidades documentadas:

- Novos comandos `Ry` para consulta de informações.
- Comandos relacionados a processos, rede, discos e configurações do sistema.
- Consultas de certificados, variáveis de ambiente, erros e histórico.
- Nova sintaxe proposta para criação e chamada de funções.
- Nova estrutura `Switch` com casos personalizados.
- Maior integração com recursos do PowerShell.

---

**RydenScript — código próprio, sintaxe própria e desenvolvimento indie.**

Desenvolvido por Daniel Saldanha, com auxílio de IA.

Projeto oficial: https://maiomcorp-oss.github.io/RydenScript/

# RydenScript v10.0.0

## 🎉 Um marco histórico!

Conseguimos alcançar um marco histórico: **o RydenScript chegou à versão 10.0.0!**

Nesta versão, foram adicionadas novas tags que expandem as possibilidades da linguagem, incluindo variáveis, operações matemáticas, condições, entrada de dados e funções.

Confira todas as novidades abaixo!

---

## 🆕 Novas tags

### 1. Variáveis — `<v>`

A tag `<v>` permite criar variáveis e armazenar valores.

**Sintaxe:**
```rs
<v> nome | valor
```

**Exemplos:**
```rs
<v> Numero | 1
<v> Texto | "Ola"
```

---

### 2. Exibir — `<exibir>`

A tag `<exibir>` permite exibir valores, textos, variáveis e resultados de operações matemáticas na janela.

**Exemplo:**
```rs
<v> texto | "oi"
<exibir> texto <exibir>
```

**Resultado esperado:**
```text
oi
```

#### Operações matemáticas

Também é possível realizar operações matemáticas utilizando variáveis.

**Exemplo:**
```rs
<v> n1 | 1
<v> n2 | 1

<exibir> n1 + n2 <exibir>
```

**Resultado esperado:**
```text
2
```

Também é possível realizar operações diretamente:

```rs
<exibir> 1 + 1 <exibir>
```

Operadores disponíveis incluem:

- `+` Adição
- `-` Subtração
- `*` Multiplicação
- `/` Divisão

---

### 3. Condições — `<se>`

A tag `<se>` permite executar determinado código caso uma condição seja verdadeira.

**Sintaxe:**
```rs
<se> variavel = valor | codigo
```

**Exemplo:**
```rs
<v> idade | 40

<se> idade = 13 | <exibir> Adolescente <exibir>
<se> idade = 40 | <exibir> adulto <exibir>
```

Nesse exemplo, o RydenScript verifica o valor da variável `idade` e executa o código correspondente à condição.

---

### 4. Entrada de dados — `input`

A entrada de dados permite solicitar informações ao usuário e armazená-las em variáveis utilizando a tag `<v>`.

**Sintaxe:**
```rs
<v> nome | input "Mensagem"
```

#### Exemplo 1: Calculadora

```rs
<v> n1 | input "Digite um numero"
<v> n2 | input "Digite outro numero"

<exibir> n1 + n2 <exibir>
```

O usuário informa dois números e o RydenScript realiza a soma.

#### Exemplo 2: Perguntas

```rs
<v> pergunta | input "Oque vc achou do site?"

<se> pergunta = "Legal" | <exibir> valeu <exibir>
```

Nesse exemplo, o programa solicita uma resposta e verifica se o usuário digitou `"Legal"`.

---

### 5. Funções — `<function>` e `<chamar>`

As funções permitem armazenar blocos de código para executá-los posteriormente.

**Sintaxe:**
```rs
<function> id | codigo |
<chamar> id
```

**Exemplo:**
```rs
<function> somar | <exibir> 1 + 1 <exibir> |

<chamar> somar
```

Nesse exemplo, a função `somar` contém uma operação matemática que será executada quando chamada.

---

## 📌 Resumo das novidades

| Tag / Recurso | Função |
|---|---|
| `<v>` | Criar variáveis |
| `<exibir>` | Exibir informações |
| `<se>` | Verificar condições |
| `input` | Receber dados do usuário |
| `<function>` | Criar funções |
| `<chamar>` | Executar funções |

---

## 🏁 Fim

Essas foram as novas funcionalidades adicionadas ao **RydenScript v10.0.0**!

Um grande passo para a evolução da linguagem e de seu ecossistema.

**RydenScript v10.0.0 — Um novo marco na história do projeto!**

# RydenScript v11.0.0

## Sobre a atualização

O **RydenScript v11.0.0** foi desenvolvido com o objetivo de aumentar a velocidade e melhorar o desempenho geral da linguagem.

Nesta atualização, o código-fonte passou por otimizações, removendo redundâncias e aprimorando processos internos para tornar a execução mais eficiente.

Além das melhorias de desempenho, esta versão também tem como objetivo ampliar a documentação oficial do RydenScript, documentando bibliotecas e funcionalidades que já existiam, mas ainda não haviam sido devidamente apresentadas.

---

## Bibliotecas específicas do RydenScript

O RydenScript possui diversas bibliotecas próprias, desenvolvidas para oferecer funcionalidades específicas sem exigir que o usuário escreva grandes quantidades de código.

A seguir estão algumas das bibliotecas disponíveis e suas respectivas funcionalidades.

### Pesquisa e navegação

| Biblioteca | Funcionalidade |
|---|---|
| `barraPesquisaGoogle` | Cria uma barra de pesquisa que direciona as buscas ao Google. |
| `irTopo` | Cria um botão que leva o usuário de volta ao topo da página. |
| `irpara` | Cria um botão que redireciona o usuário para uma URL. |
| `pagiamento` | Cria uma caixa de texto para inserir uma senha-chave que redireciona para uma página. |

### Texto e conversão

| Biblioteca | Funcionalidade |
|---|---|
| `espelharTexto` | Inverte o texto informado. |
| `encriptarB64` | Codifica um texto utilizando Base64. |
| `decriptarB64` | Decodifica textos codificados em Base64. |
| `criarTextoBaixavel` | Cria uma caixa para baixar um texto. |
| `contadorCaracteres` | Conta os caracteres digitados em uma caixa de texto. |
| `caixaAlta` | Exibe o texto em letras maiúsculas. |
| `caixaBaixa` | Exibe o texto em letras minúsculas. |
| `copiar` | Cria um botão que copia automaticamente um texto para a área de transferência. |

### Ferramentas e produtividade

| Biblioteca | Funcionalidade |
|---|---|
| `listaTarefas` | Cria uma caixa de texto para registrar tarefas e gerar notas de atividades. |
| `gerarSenha` | Gera uma senha aleatória de 12 dígitos. |
| `calculadora` | Cria uma calculadora. |
| `calculadoraIMC` | Realiza cálculos de IMC. |
| `temporizador` | Cria uma contagem regressiva e avisa quando o tempo termina. |
| `selecionarData` | Permite selecionar uma data. |
| `conversorBRL` | Converte valores informados em dólares para reais. |
| `rolarDado` | Cria e lança um dado com um limite numérico definido. |

### Interface e elementos visuais

| Biblioteca | Funcionalidade |
|---|---|
| `quadroDesenho` | Cria uma área de desenho com um botão para limpar o quadro. |
| `telaCheia` | Permite colocar a página em tela cheia após clicar em um botão. |
| `interface` | Cria elementos de interface com parâmetros de altura e cor. |
| `bloco2D` | Cria blocos visuais personalizáveis, com suporte a diferentes funcionalidades e integração com JavaScript. |
| `grid` | Cria uma grade com dimensões definidas pelo usuário. |
| `tab` | Biblioteca adicional para criação de elementos de interface. |

**Observação:** A biblioteca `interface` apresenta problemas atualmente. Recomenda-se utilizar `bloco2D` como alternativa.

### Sistema e dispositivo

| Biblioteca | Funcionalidade |
|---|---|
| `gravador` | Grava a voz do usuário em um elemento de áudio, mediante permissão. |
| `localizacao` | Exibe a localização do usuário em tempo real, mediante permissão. |
| `vibrar` | Faz o dispositivo móvel vibrar. |
| `detectarTeclas` | Exibe a última tecla pressionada pelo usuário. |
| `confirmarSaida` | Solicita confirmação antes de sair da página. |
| `notificar` | Exibe uma notificação com o texto informado. |
| `imprimir` | Permite imprimir a página. |

### Áudio e comunicação

| Biblioteca | Funcionalidade |
|---|---|
| `som` | Cria um elemento de áudio que reproduz o som de uma URL após interação. |
| `chamarZap` | Biblioteca de chamada relacionada ao WhatsApp. Funcionalidade ainda não documentada completamente. |
| `message` | Biblioteca de comunicação P2P. Atualmente não funciona corretamente. |

---

## Exemplos de utilização

Abaixo estão alguns exemplos de sintaxe das bibliotecas documentadas:

```rs
<f> barraPesquisaGoogle

<f> rolarDado 10

<f> espelharTexto "RydenScript"

<f> listaTarefas

<f> telaCheia

<f> calculadoraIMC

<f> encriptarB64 "RydenScript"

<f> decriptarB64

<f> quadroDesenho

<f> temporizador 10

<f> interface | altura: 1 | cor: black

<f> pagiamento

<f> selecionarData

<f> conversorBRL

<f> gerarSenha

<f> contadorCaracteres

<f> irTopo

<f> gravador

<f> localizacao

<f> vibrar

<f> detectarTeclas

<f> confirmarSaida

<f> chamarZap

<f> criarTextoBaixavel "RydenScript"

<f> calculadora

<f> bloco2D 50 50 50 50 gray normal

<f> grid 1 1

<f> message P2P

<f> tab

<f> som url "(URL)"

<f> notificar "(texto)"

<f> irpara "(URL)"

<f> copiar "(texto)"

<f> caixaAlta "(texto)"

<f> caixaBaixa

<f> imprimir
```

---

## Observações importantes

- Algumas bibliotecas dependem de permissões concedidas pelo usuário, como `gravador` e `localizacao`.
- A biblioteca `interface` apresenta problemas e não é recomendada atualmente.
- A biblioteca `message P2P` não está funcionando corretamente.
- A biblioteca `chamarZap` ainda precisa de documentação complementar.
- A codificação Base64 não é criptografia segura. Ela apenas transforma a representação do texto.

---

## Conclusão

Estas são algumas das bibliotecas específicas que já existiam no RydenScript, mas ainda não haviam sido documentadas oficialmente.

Embora algumas bibliotecas já possuíssem documentação, a maioria ainda não tinha suas funcionalidades devidamente explicadas.

Com o **RydenScript v11.0.0**, o objetivo é melhorar não apenas o desempenho da linguagem, mas também sua documentação e acessibilidade para desenvolvedores.

**RydenScript — Simples, direto e lógico.**

# RydenScript v12.0.0

**Uma linguagem de programação baseada em tags, desenvolvida para produtividade e simplicidade.**

O RydenScript é uma linguagem de programação de propósito geral que utiliza uma sintaxe direta por meio de tags. Seu objetivo é facilitar a criação de páginas, interfaces, softwares e automações.

O projeto utiliza HTML, CSS, JavaScript e PowerShell, combinando tecnologias da Web com recursos de automação do Windows.

## Novidades da versão 12.0.0

A versão 12.0.0 traz melhorias na estrutura de configuração das páginas, permitindo personalizar diferentes características diretamente pelo código RydenScript.

### 1. Configuração do idioma

Com a biblioteca `idioma`, é possível definir o idioma principal do documento.

**Sintaxe:**

```text
<f> idioma "pt-BR"
```

Exemplo para inglês:

```text
<f> idioma "en"
```

O idioma é informado ao navegador por meio do atributo `lang` do HTML.

Isso identifica o idioma do documento, mas não traduz automaticamente os textos.

### 2. Título personalizado

A biblioteca `titulo` permite definir o título exibido na aba do navegador.

**Sintaxe:**

```text
<f> titulo "Meu Projeto"
```

O compilador utiliza esse valor no elemento `<title>` do HTML gerado.

Assim, não é necessário abrir o HTML compilado para alterar manualmente o título padrão.

### 3. Ícone personalizado

A biblioteca `icone` permite definir o favicon da página.

O favicon é o pequeno ícone exibido na aba do navegador.

**Sintaxe:**

```text
<f> icone "logo.png"
```

Também é possível informar uma URL de imagem:

```text
<f> icone "https://exemplo.com/logo.png"
```

O compilador adiciona automaticamente a referência ao favicon no HTML gerado.

### 4. Ajuste automático de tela

A biblioteca `autoAjuste` adapta a escala da página ao espaço disponível na tela.

**Sintaxe:**

```text
<f> autoAjuste
```

A implementação utiliza uma área de referência de:

- Largura: 800 pixels.
- Altura: 450 pixels.

O ajuste considera a largura e a altura disponíveis e utiliza a menor escala calculada, preservando a proporção da página.

O recurso também permite que os componentes acompanhem a escala aplicada, sem precisar criar manualmente uma configuração para cada resolução.

### 5. Personalização do fundo

A tag `<fundo>` permite definir a cor de fundo da página.

**Sintaxe:**

```text
<fundo> white
```

Outro exemplo:

```text
<fundo> gray
```

## Exemplo de estrutura completa

Abaixo está um exemplo reunindo as configurações introduzidas na versão 12.0.0:

```text
<page1>
<fundo> white
<f> idioma "pt-BR"
<f> titulo "Meu Projeto"
<f> icone "logo.png"
<f> autoAjuste

<t> Bem-vindo ao meu projeto!

<page1>
```

Nesse exemplo, o RydenScript configura o fundo, o idioma, o título, o favicon e o ajuste automático da página.

## Tecnologias utilizadas

O RydenScript utiliza:

- **HTML:** estrutura das páginas.
- **CSS:** estilos e aparência.
- **JavaScript:** interpretação e funcionalidades.
- **PowerShell:** recursos de automação no Windows.

## Filosofia do projeto

O RydenScript busca oferecer uma programação direta, com sintaxe baseada em tags e parâmetros separados pelo caractere `|`.

A proposta é facilitar o desenvolvimento sem exigir estruturas excessivamente complexas.

## Histórico de versões

| Versão | Destaques |
|---|---|
| v11.0.0 | Otimizações de desempenho e redução de redundâncias no código |
| v12.0.0 | Configuração de idioma, título, favicon, fundo e ajuste automático de tela |

## Criador

**Daniel Saldanha Palheta Arraes**

**Maiom Corp.**

Projeto independente desenvolvido com tecnologias Web e ferramentas de automação.

## Repositórios e páginas

- Site oficial: https://maiomcorp-oss.github.io/RydenScript/
- PWA: https://maiomcorp-oss.github.io/RydenScriptPWA/
- GitHub: https://github.com/maiomcorp-oss/RydenScript

---

**RydenScript v12.0.0 — mais controle sobre a página, diretamente pelo código.**

# RydenScript v13.0.0 
# RydenScript v13.0.0 — Novas estruturas e comandos

Este documento registra as estruturas e os comandos adicionados ou ampliados na versão v13.0.0 do RydenScript.

## 1. Variáveis — `<v>`

A tag `<v>` cria ou atualiza uma variável.

**Sintaxe:**

```ryd
<v> nome | valor
```

O valor pode ser texto, número ou uma expressão matemática que use variáveis já existentes.

**Exemplo:**

```ryd
<v> nome | Daniel
<v> numero | 10
<v> resultado | numero + 5
<exibir> nome
<exibir> resultado
```

## 2. Condições — `<se>` e `<senao>`

A tag `<se>` executa uma ação quando a condição é verdadeira.

**Sintaxe:**

```ryd
<se> condição | ação
```

A tag `<senao>` permite definir uma alternativa quando a condição anterior não foi atendida.

Ela pode ser usada de duas formas:

- Com condição alternativa: `condição | ação` — funciona como uma condição alternativa.
- Sem condição: apenas a ação — funciona como alternativa padrão.

**Exemplo:**

```ryd
<v> nota | 8

<se> nota >= 7 | <exibir> Aprovado
<senao> nota < 7 | <exibir> Recuperação
```

**Operadores de comparação:**

| Operador | Significado |
|---|---|
| `=` | Igual |
| `!=` | Diferente |
| `>` | Maior que |
| `<` | Menor que |
| `>=` | Maior ou igual |
| `<=` | Menor ou igual |

As comparações de igualdade e diferença não diferenciam maiúsculas de minúsculas.

## 3. Estruturas de dados — `<dados>`

A tag `<dados>` cria um banco de dados nomeado, organizado por pares de chave e valor. Cada item fica em uma linha e usa `|` como separador.

**Sintaxe:**

```ryd
<dados> usuario
  nome | Daniel
  idade | 13
  linguagem | RydenScript
</dados>
```

Para consultar um valor, use `<exibir>` com o nome do banco e a chave:

```ryd
<exibir> usuario | nome
<exibir> usuario | linguagem
```

Se o banco ou a chave não existir, o interpretador exibe uma mensagem de erro indicando o item não encontrado.

## 4. Listas — `<lista>`

A tag `<lista>` cria uma lista com valores separados por vírgulas.

**Sintaxe:**

```ryd
<lista> nomeDaLista | item1, item2, item3
```

Para consultar um item, use o nome da lista seguido do índice entre colchetes. Os índices começam em zero.

**Exemplo:**

```ryd
<lista> frutas | Maçã, Uva, Banana

<exibir> frutas[0]
<exibir> frutas[1]
<exibir> frutas[2]
```

Resultado esperado:

```text
Maçã
Uva
Banana
```

Se a lista não existir ou o índice estiver fora do intervalo, o interpretador exibe uma mensagem de erro.

## 5. Repetição condicional — `<enquanto>`

A tag `<enquanto>` repete as linhas indentadas abaixo dela enquanto a condição for verdadeira.

**Sintaxe:**

```ryd
<enquanto> condição
  comandos
```

Não é necessário escrever uma tag de fechamento. O bloco termina quando aparece uma linha sem indentação maior que a da tag `<enquanto>`.

**Exemplo:**

```ryd
<v> contador | 0

<enquanto> contador < 3
  <exibir> contador
  <v> contador | contador + 1
```

O exemplo exibe `0`, `1` e `2`.

## 6. Repetição com contador — `<para>`

A tag `<para>` repete o bloco para uma variável contadora, do valor inicial até o valor final, incluindo os dois limites.

**Sintaxe:**

```ryd
<para> variavel | inicio, fim
  comandos
```

O contador avança de um em um. Se o valor inicial for maior que o final, ele conta de forma decrescente.

**Exemplo:**

```ryd
<para> i | 1, 5
  <exibir> i
```

O exemplo exibe os números de `1` até `5`.

## 7. Pausa — `<pausa>`

A tag `<pausa>` define um atraso em milissegundos antes da próxima saída gerada.

**Sintaxe:**

```ryd
<pausa> milissegundos
```

**Exemplo:**

```ryd
<exibir> Olá
<pausa> 2000
<exibir> Mundo
```

No exemplo, `Mundo` aparece depois de aproximadamente dois segundos.

O valor precisa ser um número positivo. Cada pausa é limitada a 60.000 milissegundos (60 segundos).

## 8. Limpar saída — `<limpar>`

A tag `<limpar>` limpa o conteúdo que já foi gerado na saída da página.

**Exemplo:**

```ryd
<exibir> Texto antigo
<limpar>
<exibir> Texto novo
```

A saída anterior é removida e o conteúdo posterior continua sendo processado.

## 9. Exibição — `<exibir>`

Além de exibir textos, valores de variáveis e expressões, `<exibir>` também permite consultar bancos de dados e listas.

**Exibir uma variável ou expressão:**

```ryd
<v> nome | RydenScript
<exibir> nome
```

**Consultar um banco de dados:**

```ryd
<exibir> usuario | nome
```

**Consultar um item de lista:**

```ryd
<exibir> frutas[0]
```

## 10. Indentação dos blocos

As estruturas `<enquanto>` e `<para>` usam indentação para reconhecer o corpo do bloco.

- As linhas internas devem ter mais espaços ou tabulações à esquerda do que a linha de abertura.
- O bloco termina quando uma linha seguinte volta ao mesmo nível de indentação ou a um nível menor.
- Não são necessárias tags de fechamento para `<enquanto>` e `<para>`.
- É possível organizar estruturas dentro de outras estruturas, respeitando a indentação.

**Exemplo:**

```ryd
<para> i | 1, 3
  <se> i = 2 | <exibir> Número dois
  <senao> <exibir> Outro número
```

## 11. Limites de execução

Para reduzir o risco de travamento durante a expansão dos blocos:

- `<enquanto>` e `<para>` têm limite de 500 repetições por bloco.
- A expansão de blocos aninhados tem limite de profundidade 20.
- `<pausa>` aceita no máximo 60.000 milissegundos por comando.

Esses limites são proteções do interpretador.

---

**RydenScript v13.0.0**

Documentação das estruturas de variáveis, condições, dados, listas, repetição, pausa e limpeza de saída.

# RydenScript v15.0.0

## 🚀 Novidades da atualização

A versão **15.0.0** trouxe uma grande evolução ao sistema de execução do RydenScript, introduzindo um sistema de funções que permite executar códigos da linguagem por meio de eventos `Onclick`.

### 1. Sistema de funções `<function>`

Foi adicionada a tag `<function>`, que permite criar funções personalizadas com comandos RydenScript dentro de seu bloco.

**Exemplo:**

```ryd
<function> saudacao |
<exibir> Olá!
<exibir> Bem-vindo ao RydenScript!
|
```

As funções podem ser chamadas por elementos da interface.

### 2. Integração com Onclick

Agora é possível associar funções a elementos como:

- `<b>` — Botões.
- `<p>` — Parágrafos.
- `<t>` — Títulos.

**Exemplo:**

```ryd
<b> Meu Botão <b> Onclick: saudacao
```

Quando o usuário clicar no botão, a função `saudacao` será executada.

### 3. Interpretador compartilhado

As funções passaram a utilizar o mesmo interpretador principal do RydenScript.

Isso permite executar comandos e bibliotecas da linguagem dentro de uma função, sem depender de um interpretador separado e limitado.

### 4. Execução na página atual

As funções agora são executadas dentro do contexto da página que já está aberta.

- Não é necessário recompilar toda a página a cada clique.
- As funções podem utilizar variáveis já existentes.
- As alterações são inseridas na página atual.
- As saídas são adicionadas dentro da página existente, sem criar outra estrutura `<page1>`.

### 5. Compartilhamento de variáveis

As funções podem utilizar variáveis declaradas anteriormente no programa.

**Exemplo:**

```ryd
<v> n1 | 1
<v> n2 | 1

<exibir> n1
<exibir> n2

<b> botão somar <b> Onclick: somar

<function> somar |
<exibir> n1 + n2
|
```

Ao clicar no botão, a função utiliza os valores de `n1` e `n2` e exibe o resultado `2`.

---

## 📌 Resumo da atualização

| Recurso | Novidade |
|---|---|
| `<function>` | Criação de funções |
| `Onclick` | Chamada de funções por elementos |
| Interpretador | Execução compartilhada |
| Página atual | Execução sem recompilação completa |
| Variáveis | Compartilhamento de estado |
| Saídas | Inserção dentro da página existente |

## 🎯 Objetivo da v15.0.0

Tornar o RydenScript mais dinâmico e permitir que os desenvolvedores criem interfaces interativas, reutilizem códigos e executem funções sem precisar reconstruir toda a página.

**RydenScript v15.0.0 — Mais dinamismo, reutilização e interatividade.**

Desenvolvido por Daniel Saldanha — MaiomCorp.

# RydenScript v15.1.0

## Bibliotecas Dinâmicas e Manipulação de Componentes

A versão **15.1.0** do RydenScript amplia as possibilidades de interação com páginas já compiladas, adicionando bibliotecas dinâmicas que permitem modificar componentes durante a execução de funções.

O objetivo desta atualização é permitir que o desenvolvedor altere a interface sem precisar recompilar a página inteira.

## Novidades

### 1. Biblioteca `excluircomponente`

Adiciona a possibilidade de excluir um componente da página usando seu ID.

**Sintaxe:**

```ryd
<f> excluircomponente "id_do_componente"
```

**Exemplo:**

```ryd
<page1>

<p> Este texto será removido <p> Id: texto1

<function> remover |
    <f> excluircomponente "texto1"
|

<b> Remover texto <b> Onclick: remover
```

Ao clicar no botão, o componente com o ID `texto1` é removido da página.

### 2. Biblioteca `alterarcomponente`

Permite substituir um componente existente por outro, utilizando a própria sintaxe do RydenScript.

**Sintaxe:**

```ryd
<f> alterarcomponente "id_do_componente" : declaração
```

Depois dos dois-pontos (`:`), o desenvolvedor escreve uma declaração normal do RydenScript.

**Exemplo:**

```ryd
<page1>

<p> Texto Original <p> Id: texto1

<function> alterar |
    <f> alterarcomponente "texto1" : <p> Texto Modificado! <p> fonte: Arial
|

<b> Alterar texto <b> y: 100px | Onclick: alterar
```

Ao clicar no botão:

- O componente original é localizado pelo ID.
- A declaração RydenScript é interpretada.
- O novo HTML é gerado.
- O componente antigo é substituído pelo novo.
- O novo componente permanece na mesma posição do anterior e recebe o mesmo ID.

### 3. Manipulação dinâmica da interface

Com as novas bibliotecas, as funções podem modificar componentes que já existem na página.

Isso permite criar interfaces mais interativas e dinâmicas, sem precisar reconstruir toda a página.

## Compatibilidade com `<function>`

As bibliotecas dinâmicas foram integradas ao sistema de execução de funções do RydenScript.

Exemplo:

```ryd
<function> atualizar |
    <f> alterarcomponente "titulo" : <t> Novo Título <t>
|

<b> Atualizar <b> Onclick: atualizar
```

A função executa a alteração quando é chamada pelo evento `Onclick`.

### 2. Biblioteca `Alert`

Permite exibir uma caixa de alerta durante a execução de uma função.

**Sintaxe:**

```ryd
<f> Alert "Mensagem"
```

**Exemplo:**

```ryd
<function> avisar |
    <f> Alert "Olá! Esta é uma mensagem."
|

<b> Mostrar alerta <b> Onclick: avisar
```

Ao clicar no botão, a mensagem será exibida em uma caixa de alerta.

## Extensão de IDs nos componentes

Foi adicionada a extensão de IDs aos seguintes componentes:

- `<f>`
- `<p>`
- `<t>`
- `<b>`

Agora é possível identificar componentes individualmente usando `Id:`.

**Exemplo:**

```ryd
<p> Meu texto <p> Id: texto1
<t> Meu título <t> Id: titulo1
<b> Meu botão <b> Id: botao1
<f> Alert "Olá" <f> Id: alerta1
```

Essa extensão permite localizar componentes específicos e utilizar bibliotecas dinâmicas, como `excluircomponente` e `alterarcomponente`, com maior controle sobre a interface.

## Resumo da versão

| Recurso | Descrição |
|---|---|
| `excluircomponente` | Remove um componente pelo ID |
| `alterarcomponente` | Substitui um componente por uma declaração RydenScript |
| Integração com `<function>` | Executa alterações durante a execução |
| Preservação da posição | O novo componente ocupa o lugar do anterior |
| Reutilização do ID | O componente substituto mantém o ID original |

## Evolução do RydenScript

A versão 15.1.0 representa mais um passo na evolução do RydenScript, trazendo maior controle sobre elementos da interface e permitindo que funções modifiquem páginas já construídas.

**RydenScript — MaiomCorp**

Criado por Daniel Saldanha.

# RydenScript v15.2.0

## Novidades da atualização

A versão 15.2.0 amplia a interação entre os componentes da página e as funções do RydenScript.

Nesta atualização, foram adicionados recursos para acessar valores de componentes através de seus IDs, permitindo criar operações e interações dinâmicas sem precisar recompilar a página inteira.

## 1. Tag `<textbox>`

A tag `<textbox>` permite criar campos de texto personalizados para receber informações do usuário.

### Sintaxe básica

```rydenscript
<textbox> Digite seu nome <textbox>
```

### Personalização

O `<textbox>` possui opções para personalizar sua aparência e posição.

| Opção | Funcionalidade |
|---|---|
| `Id` | Define um identificador para o componente |
| `x` | Define a posição horizontal |
| `y` | Define a posição vertical |
| `tamanho` | Define o tamanho do campo |
| `fundo` | Define a cor de fundo |
| `cor` | Define a cor do texto |
| `fonte` | Define a fonte do texto |

### Exemplo completo

```rydenscript
<textbox> Digite seu nome <textbox> Id: nome | x: 50px | y: 100px | tamanho: 250px | fundo: White | cor: Black | fonte: Arial
```

Com essas opções, é possível personalizar o campo de entrada sem precisar escrever HTML ou CSS manualmente.

## 2. IDs com `^ID^`

Agora é possível acessar o conteúdo de um componente através do seu ID utilizando a sintaxe `^ID^`.

### Exemplo

```rydenscript
<textbox> Primeiro número <textbox> Id: n1
```

Para acessar o conteúdo desse campo:

```rydenscript
^n1^
```

O RydenScript procura o componente pelo ID dentro da página de visualização.

Para campos de entrada, o valor recuperado é o conteúdo digitado pelo usuário.

## 3. Integração com `<v>`

A tag `<v>` recebeu suporte para utilizar IDs diretamente em suas expressões.

Isso permite realizar cálculos utilizando os valores inseridos nos componentes.

### Exemplo

```rydenscript
<textbox> Primeiro número <textbox> Id: n1
<textbox> Segundo número <textbox> Id: n2

<function> somar |
<v> resultado | ^n1^ + ^n2^
<exibir> resultado
|
```

Nesse exemplo:

1. O usuário informa o primeiro número.
2. O usuário informa o segundo número.
3. Ao executar a função `somar`, o RydenScript recupera os valores dos campos.
4. A expressão matemática é calculada.
5. O resultado é armazenado na variável `resultado`.
6. O resultado é exibido na página.

## 4. Integração com `<function>`

O recurso funciona dentro de `<function>`, permitindo executar operações com os valores atuais dos componentes quando a função é chamada.

### Exemplo com botão

```rydenscript
<textbox> Primeiro número <textbox> Id: n1
<textbox> Segundo número <textbox> Id: n2

<b> Somar <b> Onclick: somar

<function> somar |
<v> resultado | ^n1^ + ^n2^
<exibir> resultado
|
```

O botão executa a função `somar`, que utiliza os valores atuais dos campos.

## 5. Compatibilidade com variáveis

O `<v>` continua aceitando os recursos anteriores:

- Declaração e atribuição de variáveis.
- Operações matemáticas.
- Utilização de outras variáveis.
- Entrada de dados com `input`.
- Armazenamento dos resultados em `window.rydVars`.

O suporte a `^ID^` amplia essas funcionalidades sem substituir os recursos existentes.

## Resumo da atualização

| Recurso | Funcionalidade |
|---|---|
| `<textbox>` | Criação de campos de entrada |
| `Id` | Identificação dos componentes |
| `x` e `y` | Posicionamento |
| `tamanho` | Personalização do tamanho |
| `fundo` | Cor de fundo |
| `cor` | Cor do texto |
| `fonte` | Família tipográfica |
| `^ID^` | Recuperação do conteúdo dos componentes |
| `<v>` | Utilização de IDs em expressões |
| `<function>` | Execução de operações com valores dos componentes |

## Conclusão

O RydenScript v15.2.0 amplia as possibilidades de criação de aplicações interativas, permitindo personalizar campos de entrada, acessar seus valores e utilizar essas informações em funções.

Com essa atualização, fica mais fácil desenvolver calculadoras, formulários e outras aplicações dinâmicas utilizando a própria linguagem RydenScript.

**RydenScript — código direto, produtividade e liberdade para criar.**

# RydenScript v15.3.0

**Uma atualização focada em recursos de programação, verificação de código, depuração e exportação independente de projetos.**

Desenvolvido por **Daniel Saldanha Palheta Arraes — MaiomCorp**.

---

## Sobre a atualização

A versão 15.3.0 do RydenScript amplia os recursos da linguagem e do seu ambiente de desenvolvimento. A atualização reúne melhorias no interpretador, execução de funções, interação com componentes, verificação de código e exportação de projetos.

Um dos principais objetivos desta versão é permitir que projetos exportados continuem funcionando de maneira independente, levando consigo o mecanismo necessário para interpretar e executar o código RydenScript.

## 1. Sistema de funções

A linguagem passa a contar com o recurso `<function>`, permitindo criar funções personalizadas que podem ser chamadas por eventos.

Exemplo:

```rydenscript
<b> Clique aqui <b> Onclick: clique

<function> clique |
  <exibir> Olá, mundo!
|
```

Nesse exemplo:
- `<function>` declara uma função.
- `clique` identifica a função.
- `Onclick` associa o evento ao componente.
- O código dentro da função é executado quando o evento acontece.

As funções podem executar comandos RydenScript, incluindo recursos e bibliotecas disponíveis no interpretador.

## 2. Eventos Onclick

O atributo `Onclick` permite associar funções aos componentes compatíveis.

Nesta atualização, o sistema contempla:
- `<b>`
- `<p>`
- `<t>`

Isso permite criar interfaces interativas sem precisar escrever manualmente todo o JavaScript correspondente aos eventos.

## 3. Interpolação de componentes

O sistema de interpolação permite recuperar valores de componentes por meio de seus identificadores.

Exemplo:

```rydenscript
<textbox> Digite seu nome <textbox> Id: nome

<exibir> Olá, ^^nome^^!
```

O mecanismo permite utilizar valores dos componentes em outros elementos e comandos.

A interpolação também é importante para projetos que precisam atualizar informações dinamicamente.

## 4. Alteração de componentes

O recurso `alterarcomponente` permite modificar componentes identificados no projeto.

Exemplo:

```rydenscript
<function> atualizar |
  <f> alterarcomponente "texto": <t> Novo conteúdo <t>
|
```

Combinado com funções e eventos, permite criar interfaces que mudam conforme as interações do usuário.

## 5. Verificação de código: `existido` e `executado`

A versão 15.3.0 adiciona mecanismos para verificar informações sobre o código.

### `existido`

Verifica se determinado texto está presente no código-fonte do projeto.

Seu comportamento considera a presença do texto no código, mesmo que ele não corresponda necessariamente a um comando válido.

### `executado`

Verifica se determinado comando foi executado pelo interpretador.

Diferentemente de `existido`, esse mecanismo considera os comandos registrados durante a execução.

### Verificação de bibliotecas

O sistema também permite verificar a presença de bibliotecas no código, ampliando as possibilidades de análise dos projetos.

## 6. Debugger atualizado

O debugger recebe melhorias para identificar problemas no código RydenScript.

Entre os recursos do sistema de depuração estão:
- Identificação de possíveis erros de sintaxe.
- Indicação visual de linhas problemáticas.
- Destaque de erros por meio da cor vermelha.
- Verificação das bibliotecas reconhecidas pelo interpretador.

O objetivo é facilitar a identificação de problemas durante o desenvolvimento.

## 7. Interpretador nos projetos exportados

Uma das principais melhorias da v15.3.0 está no sistema de exportação.

Anteriormente, um projeto exportado poderia depender de recursos disponíveis no ambiente de desenvolvimento.

Com a atualização, o HTML exportado passa a incorporar o mecanismo necessário para interpretar e executar o projeto.

Isso permite que o projeto carregue seu próprio ambiente de execução, sem precisar abrir o RydenScript Studio separadamente.

### Como funciona

1. O Studio recebe o código RydenScript.
2. O compilador processa o código.
3. O sistema prepara o ambiente de execução.
4. O mecanismo do RydenScript é incorporado ao HTML exportado.
5. O projeto abre com seu próprio ambiente de execução.

O resultado é um arquivo HTML que contém o mecanismo necessário para executar o projeto.

## 8. Preservação das configurações da página

A exportação também preserva os metadados configurados pelo desenvolvedor.

### Título

```rydenscript
<f> titulo "Minha Página"
```

Define o título do documento.

### Idioma

```rydenscript
<f> idioma "pt-BR"
```

Define o idioma do documento HTML.

### Ícone

```rydenscript
<f> icone "R.ico"
```

Define o ícone da página.

Essas configurações são recuperadas do HTML produzido pelo compilador e utilizadas também no documento externo exportado.

## 9. Bibliotecas do RydenScript

O sistema de bibliotecas continua integrado ao ambiente de desenvolvimento.

As bibliotecas permitem ampliar as funcionalidades dos projetos sem exigir que o desenvolvedor implemente cada recurso manualmente.

A atualização também contempla a verificação das bibliotecas pelo sistema de análise do código.

## 10. Compatibilidade dos projetos exportados

O objetivo da exportação é entregar projetos que possam ser abertos diretamente no navegador.

O HTML exportado incorpora o mecanismo de execução do RydenScript e mantém os recursos necessários para interpretar o código do projeto.

Isso reduz a dependência do ambiente de desenvolvimento original.

---

## Objetivos da versão 15.3.0

- Ampliar os recursos da linguagem.
- Facilitar a criação de interfaces interativas.
- Permitir a criação e execução de funções.
- Melhorar a verificação do código-fonte.
- Aprimorar a depuração.
- Tornar a exportação de projetos mais independente.
- Preservar as configurações dos documentos exportados.

## Projeto oficial

- **Site:** https://maiomcorp-oss.github.io/RydenScript/
- **PWA:** https://maiomcorp-oss.github.io/RydenScriptPWA/
- **Repositório:** https://github.com/maiomcorp-oss/RydenScript

## Créditos

**RydenScript** é um projeto independente desenvolvido por Daniel Saldanha Palheta Arraes, integrante do ecossistema MaiomCorp, com auxílio de inteligência artificial.

**RydenScript v15.3.0 — MaiomCorp.**

# RydenScript v16.0.0 — Conjuntos dinâmicos e evolução do bloco2D

## 1. Introdução

A versão 16.0.0 do RydenScript introduz novos recursos para criação e manipulação de interfaces, permitindo organizar componentes em grupos, modificar conjuntos dinamicamente e personalizar elementos gráficos com mais liberdade.

Esta atualização também expande a biblioteca `bloco2D`, adicionando configurações de arredondamento e rotação.

---

## 2. Novo elemento `<conjunto>`

O `<conjunto>` permite agrupar vários elementos em um único componente identificado por um ID.

### Sintaxe

```ryd
<conjunto>
  CONTEÚDO
<conjunto> Id: nome
```

### Exemplo

```ryd
<conjunto>
<t> Olá Mundo <t>
<b> Meu botão <b>
<f> bloco2D 100 100 100 100 gray normal 100
<conjunto> Id: painel
```

Todos os elementos declarados dentro do conjunto passam a pertencer ao mesmo contêiner.

### Aplicações

- Agrupar elementos de interface.
- Criar painéis.
- Organizar telas.
- Agrupar elementos gráficos.
- Facilitar alterações e exclusões.

---

## 3. Parâmetro de visibilidade

O fechamento do conjunto permite definir se ele começa visível ou oculto.

### Oculto

```ryd
<conjunto> Id: painel | visivel: false
```

### Visível

```ryd
<conjunto> Id: painel | visivel: true
```

Quando não informado, o conjunto permanece visível por padrão.

---

## 4. Alteração dinâmica com `alterarcomponente`

O comando `alterarcomponente` permite substituir o conteúdo de um conjunto existente.

### Exemplo

```ryd
<f> alterarcomponente "painel": <conjunto>
<t> Novo conteúdo <t>
<b> Novo botão <b>
<conjunto> Id: painel
```

Isso permite reconstruir o conteúdo de um painel sem precisar recriar toda a página.

O conjunto também pode ser utilizado dentro de funções.

---

## 5. Exclusão com `excluircomponente`

O comando `excluircomponente` permite remover um conjunto inteiro usando seu ID.

### Exemplo

```ryd
<f> excluircomponente "painel"
```

Isso remove o contêiner e os elementos que estão dentro dele.

---

## 6. Novos parâmetros da biblioteca `bloco2D`

A biblioteca `bloco2D` recebeu duas novas configurações gráficas:

- **Redondice:** controla o arredondamento dos cantos do bloco.
- **Rotação:** controla a rotação do bloco.

### Nova sintaxe

```ryd
<f> bloco2D 100 100 100 100 gray normal (redondice) (rotação)
```

### Exemplo

```ryd
<f> bloco2D 100 100 100 100 blue normal 100 45
```

Nesse exemplo, o bloco possui arredondamento de 100 e rotação de 45 graus.

Os dois parâmetros ampliam as possibilidades de criação de interfaces, cenários e elementos de jogos.

---

## 7. Exemplo prático: seletor de cores

O exemplo abaixo combina conjuntos, caixas de texto, funções e alteração dinâmica de componentes.

```ryd
<page1>
<t> Escolha a cor da sua bolinha <t>

<conjunto>
<f> bloco2D 100 100 100 100 gray normal 100
<conjunto> Id: bolinha

<textbox> Digite a cor <textbox> Id: cor | y: 250px
<b> Ok <b> Onclick: mudar | y: 290px

<function> mudar |
<f> alterarcomponente "bolinha": <conjunto>
<f> bloco2D 100 100 100 100 ^cor^ normal 100
<conjunto> Id: bolinha
|
```

O usuário digita uma cor e pressiona o botão. A função captura o valor da caixa de texto e reconstrói o conjunto com a nova cor.

---

## 8. Conclusão

A versão 16.0.0 amplia a capacidade do RydenScript de criar interfaces dinâmicas e aplicações interativas.

Com o `<conjunto>`, os desenvolvedores podem organizar componentes e manipulá-los como unidades. Já os novos parâmetros do `bloco2D` permitem criar elementos gráficos mais personalizados.

**RydenScript v16.0.0 — mais controle, organização e liberdade para desenvolver.**

# RydenScript v16.1.0

**Uma linguagem de programação baseada em tags, criada pela MaiomCorp.**

O RydenScript é uma linguagem que permite desenvolver páginas, interfaces, componentes, animações e aplicações utilizando uma sintaxe própria baseada em tags.

Seu interpretador transforma os comandos RydenScript em funcionalidades executáveis no navegador.

---

## ✨ Principais recursos

- Linguagem baseada em tags.
- Criação e organização de interfaces.
- Componentes 2D com suporte a rotação e cantos arredondados.
- Variáveis e operações matemáticas.
- Condicionais e estruturas de repetição.
- Funções personalizadas.
- Agrupamento de componentes com `<conjunto>`.
- Alteração e exclusão dinâmica de componentes.
- Controle de tempo com `<pausa>`.
- Criação de animações por comandos sequenciais.
- Compilação para HTML.

## 🚀 Estrutura básica

```rydenscript
<page1>
<fundo> LightBlue
<f> idioma "pt-BR"
<f> titulo "Minha Página"
<f> autoAjuste

<t> Olá, mundo!
<page1>
```

### Configurações da página

| Comando | Função |
|---|---|
| `<fundo>` | Define o fundo da página. |
| `<f> idioma` | Define o idioma. |
| `<f> titulo` | Define o título. |
| `<f> autoAjuste` | Ajusta automaticamente a página. |

## 📝 Textos e identificadores

O comando `<t>` permite criar textos na página.

```rydenscript
<t> Olá, mundo! <t> x: 20px | Id: texto
```

O parâmetro `Id:` permite identificar o componente.

## 📦 Conjuntos

A tag `<conjunto>` permite agrupar vários componentes em uma única estrutura.

```rydenscript
<conjunto>
<f> bloco2D 100 100 50 50 gray normal 10
<t> Meu bloco
<conjunto> Id: painel
```

### Visibilidade

O conjunto aceita o parâmetro `visivel:`.

```rydenscript
<conjunto>
<t> Painel oculto
<conjunto> Id: painel | visivel: false
```

## 🔄 Alteração de componentes

O comando `<f> alterarcomponente` permite substituir o conteúdo de um componente identificado por ID.

```rydenscript
<f> alterarcomponente "painel":<conjunto>
<t> Novo conteúdo
<conjunto> Id: painel
```

A alteração pode ser executada dentro ou fora de uma `<function>`.

## 🗑️ Exclusão de componentes

O comando `<f> excluircomponente` remove um componente identificado por ID.

```rydenscript
<f> excluircomponente "painel"
```

## ⏱️ Controle de tempo

O comando `<pausa>` define um intervalo de espera em milissegundos.

```rydenscript
<pausa> 100
<f> excluircomponente "painel"
```

Também pode ser utilizado em funções para organizar operações sequenciais.

## ⚙️ Funções

As funções permitem agrupar comandos e executá-los por meio de eventos ou chamadas.

```rydenscript
<b> Executar <b> Onclick: executar | Id: btn

<function> executar |
<t> Função executada!
|
```

## 🧊 Componentes 2D

O comando `bloco2D` permite criar componentes gráficos retangulares.

Sintaxe:

```rydenscript
<f> bloco2D x y largura altura cor (função) (redondice) (rotação)
```

Exemplo:

```rydenscript
<f> bloco2D 100 100 50 50 gray normal 10 45
```

O exemplo cria um bloco com cantos arredondados e rotação de 45 graus.

## 🎬 Criando animações

É possível combinar `<pausa>` e `<f> alterarcomponente` para criar animações.

```rydenscript
<function> animacao |
<pausa> 100
<f> alterarcomponente "bloco":<conjunto>
<f> bloco2D 100 100 50 50 gray normal 10 10
<conjunto> Id: bloco

<pausa> 200
<f> alterarcomponente "bloco":<conjunto>
<f> bloco2D 100 100 50 50 gray normal 10 50
<conjunto> Id: bloco

<pausa> 300
<f> alterarcomponente "bloco":<conjunto>
<f> bloco2D 100 100 50 50 gray normal 10 90
<conjunto> Id: bloco
|
```

Essa técnica permite criar animações modificando componentes ao longo do tempo, sem precisar escrever JavaScript diretamente.

## 🛠️ Tecnologias utilizadas

- HTML
- CSS
- JavaScript
- PowerShell (integrações para Windows)

## 🏢 Créditos

**RydenScript** é um projeto independente desenvolvido por Daniel Saldanha, sob a identidade MaiomCorp.

Versão documentada: **16.1.0**

# RydenScript v16.2.0

### Atualização de estabilidade — Variáveis e entrada de dados

A RydenScript v16.2.0 é uma atualização focada na correção e estabilidade do interpretador, especialmente no sistema de variáveis e na entrada de dados.

O objetivo desta versão é garantir que os programas consigam declarar variáveis, receber informações do usuário e utilizar esses valores durante a execução.

---

## 1. Objetivos da versão

A versão 16.2.0 concentra seu desenvolvimento em:

- Corrigir problemas na declaração de variáveis com `<v>`.
- Corrigir o funcionamento do comando `input`.
- Melhorar a captura de informações digitadas pelo usuário.
- Garantir o funcionamento das variáveis durante a execução.
- Testar operações matemáticas utilizando valores recebidos por entrada.

## 2. Sistema de variáveis

O comando `<v>` permite declarar variáveis e armazenar valores.

### Sintaxe

```ryd
<v> nome | valor
```

### Exemplo

```ryd
<v> n1 | 10
<v> n2 | 20

<exibir> n1
<exibir> n2
```

As variáveis podem ser utilizadas posteriormente em expressões e operações.

## 3. Entrada de dados — input

A entrada de dados permite solicitar informações ao usuário durante a execução do programa.

### Sintaxe

```ryd
<v> variavel | input "Mensagem"
```

### Exemplo

```ryd
<v> nome | input "Digite seu nome"

<exibir> nome
```

Nesse exemplo:
1. O programa solicita o nome do usuário.
2. O usuário informa um valor.
3. O valor recebido é armazenado na variável `nome`.
4. O comando `<exibir>` apresenta o conteúdo da variável.

## 4. Exemplo prático — Sistema de notas

O exemplo abaixo utiliza entrada de dados, variáveis, operações matemáticas e condições.

```ryd
<page1>

<v> n1 | input "Digite a nota do primeiro trimestre"
<v> n2 | input "Digite a nota do segundo trimestre"
<v> n3 | input "Digite a nota do terceiro trimestre"

<v> resultado | n1 + n2 + n3

<exibir> resultado

<se> resultado <= 18 | <exibir> Recuperação
<se> resultado > 18 | <exibir> Passou na matéria
```

O programa recebe três valores, calcula a soma e verifica o resultado.

**Observação:** as entradas precisam ser interpretadas numericamente para que as operações matemáticas funcionem corretamente.

## 5. Escopo de desenvolvimento

A v16.2.0 possui um escopo específico: corrigir os recursos existentes, sem adicionar uma grande quantidade de novas funcionalidades.

| Recurso | Objetivo |
|---|---|
| `<v>` | Correção das variáveis |
| `input` | Correção da entrada de dados |
| Operações | Testes com valores armazenados |
| Interpretador | Maior estabilidade |

## 6. Próxima versão — v16.3.0

A v16.3.0 terá um objetivo diferente: ampliar o reconhecimento de comandos no debugger.

Entre os objetivos planejados estão:

- Adicionar os demais comandos do RydenScript ao debugger.
- Melhorar o reconhecimento das instruções.
- Evitar problemas de interpretação de linhas.
- Aprimorar a identificação de erros.

As mudanças do debugger ficam reservadas para a v16.3.0.

---

## 7. Conclusão

A RydenScript v16.2.0 representa uma etapa de estabilização do interpretador.

Em vez de adicionar funcionalidades sem antes corrigir os recursos existentes, esta atualização prioriza a confiabilidade das variáveis e da entrada de dados.

**RydenScript — MaiomCorp**

*Uma linguagem criada para simplificar o desenvolvimento de aplicações.*

# RydenScript v16.3.0

## Atualização do Debugger

A versão 16.3.0 do RydenScript traz melhorias no sistema de depuração, ampliando o reconhecimento de comandos, tags e bibliotecas da linguagem.

### 🔍 1. Reconhecimento de bibliotecas

O Debugger foi atualizado para reconhecer as bibliotecas disponíveis no RydenScript, permitindo identificar seus nomes durante a análise do código.

### 🧩 2. Reconhecimento de novas tags

Foram adicionadas novas tags ao sistema de reconhecimento do Debugger, incluindo:

- `<image>`
- `<video>`

Também foram considerados os comandos `<iframe>` e `<P2P>`.

### 📄 3. Comandos especiais

O reconhecimento foi ampliado para incluir comandos especiais, como:

- Paginação (`pagina` / `pagiamento`).
- Comandos de gerenciamento de páginas.
- Outros comandos disponíveis no interpretador.

### 🎯 Objetivo da atualização

Tornar o Debugger mais completo e compatível com os recursos disponíveis na linguagem RydenScript, ampliando sua capacidade de reconhecer os elementos utilizados pelos desenvolvedores.

---

**RydenScript v16.3.0 — Debugger mais completo, reconhecimento ampliado.**

# RydenScript v17.0.0
### Nova geração de execução e variáveis

A **RydenScript v17.0.0** chegou trazendo melhorias importantes para a execução de código, chamadas de funções e utilização de variáveis.

Nesta versão, o programador ganha mais liberdade para executar comandos diretamente, reutilizar funções e acessar valores por identificadores.

---

## 1. Execução de funções com `<exibir>`

Agora o comando `<exibir>` também pode chamar funções declaradas com `<function>`.

### Exemplo:

```rydenscript
<function> saudacao |
<exibir> Olá mundo <exibir>
|

<exibir> saudacao
```

Nesse exemplo, a função `saudacao` é declarada e posteriormente executada através de `<exibir>`.

**Novidade:** `<exibir>` deixa de ser limitado à apresentação de conteúdo e também permite chamar funções.

---

## 2. Execução direta com `<se>`

O comando `<se>` agora consegue executar comandos RydenScript diretamente quando sua condição é verdadeira.

### Exemplo:

```rydenscript
<v> numero | 1

<se> numero = 1 | <t> O número é 1.
```

Quando `numero` possui o valor `1`, o conteúdo depois do separador `|` é executado.

Isso permite utilizar comandos sem precisar colocá-los dentro de `<exibir>`.

---

## 3. Variáveis com identificadores de resultado

As variáveis declaradas com `<v>` agora recebem um ID de resultado.

Esse identificador permite acessar o valor da variável utilizando a sintaxe `^id^` em diferentes partes do código.

### Exemplo:

```rydenscript
<v> numero | 100
<v> nome | Maiom

<t> Número: ^numero^
<t> Nome: ^nome^
```

Os identificadores `numero` e `nome` permitem reutilizar os valores armazenados nas variáveis.

**Novidade:** os valores podem ser chamados diretamente em outros comandos RydenScript usando `^id^`.

---

## 4. Resumo das novidades

| Recurso | Novidade |
|---|---|
| `<exibir>` | Pode chamar funções |
| `<se>` | Executa comandos quando a condição é verdadeira |
| `<v>` | Variáveis recebem IDs de resultado |
| `^id^` | Permite acessar valores das variáveis |

---

## Conclusão

A RydenScript v17.0.0 representa uma evolução na flexibilidade da linguagem.

Com funções reutilizáveis, execução condicional direta e identificadores de resultado, os desenvolvedores podem escrever códigos mais dinâmicos e organizar melhor seus projetos.

**RydenScript v17.0.0 — Mais liberdade para programar.**

Projeto independente desenvolvido pela MaiomCorp.

# RydenScript v17.1.0
## Documentação oficial — Sistema de interpretação e análise de dados

**Desenvolvido por:** MaiomCorp  
**Versão:** 17.1.0

---

## 1. Introdução

A RydenScript v17.1.0 introduz um conjunto de recursos para ampliar as possibilidades de interpretação de textos, identificação de palavras-chave, classificação de informações e desenvolvimento de sistemas de inteligência artificial baseados em regras.

A atualização expande as capacidades da estrutura `<se>`, adicionando três condições:

- `:tiver`
- `:for`
- `:prioridade`

Esses recursos permitem criar sistemas capazes de analisar informações e executar ações de acordo com o conteúdo recebido.

## 2. Condição `:tiver`

A condição `:tiver` verifica se uma variável contém determinado termo.

**Sintaxe:**

```ryd
<se> variável:tiver = palavra | ação
```

**Exemplo:**

```ryd
<v> mensagem | "Eu gosto de programação"

<se> mensagem:tiver = programação | <exibir> Palavra encontrada!
```

**Resultado:**

```text
Palavra encontrada!
```

A condição é útil para:
- Identificação de palavras-chave.
- Pesquisa em textos.
- Classificação de informações.
- Reconhecimento de termos em mensagens.

## 3. Condição `:for`

A condição `:for` permite verificar várias alternativas. Basta uma delas corresponder para executar a ação.

**Sintaxe:**

```ryd
<se> variável:for = termo1 & termo2 & termo3 | ação
```

**Exemplo:**

```ryd
<v> pergunta | "Quero aprender programação"

<se> pergunta:for = programação & Python & JavaScript | <exibir> Assunto relacionado à programação!
```

Nesse exemplo, a condição é satisfeita porque a palavra `programação` aparece na variável.

**Aplicações:**
- Reconhecimento de diferentes formas de expressão.
- Identificação de categorias.
- Sistemas de respostas automáticas.
- Classificação de textos por alternativas.

## 4. Condição `:prioridade`

A condição `:prioridade` permite definir uma regra prioritária.

Quando uma condição prioritária corresponde, as demais condições da avaliação daquela mensagem deixam de ser executadas.

**Sintaxe:**

```ryd
<se> variável:prioridade = termo | ação
```

**Exemplo:**

```ryd
<se> pergunta:prioridade = socorro | <exibir> RydenScript: OQ HOUVE!!??

<se> pergunta:tiver = socorro | <exibir> Como posso ajudar?
```

Quando a palavra `socorro` é identificada pela condição prioritária, somente sua ação deve ser executada.

**Aplicações:**
- Tratamento de intenções prioritárias.
- Controle de respostas.
- Prevenção de respostas genéricas concorrentes.
- Organização de regras de interpretação.

## 5. Aplicação em inteligência artificial

A combinação das três condições permite construir sistemas de interpretação baseados em regras.

**Exemplo de um sistema simples:**

```ryd
<se> pergunta:prioridade = socorro | <exibir> RydenScript: OQ HOUVE!!??

<se> pergunta:ligar = quero & programar | <exibir> Você quer aprender programação!

<se> pergunta:for = Python & JavaScript & PHP | <exibir> Vamos falar sobre linguagens de programação!

<se> pergunta:tiver = oi | <exibir> Olá! Como você está?
```

Esse tipo de estrutura permite que o desenvolvedor defina como o sistema deve interpretar diferentes mensagens.

## 6. Aplicação em análise de dados

Os recursos também podem ser utilizados para analisar textos e identificar informações específicas.

**Exemplo:**

```ryd
<v> dado | "A programação evolui muito"

<se> dado:tiver = ajuda | <exibir> Tem ajuda

<se> dado:tiver = programação | <exibir> Tem programação

<se> dado:tiver = tecnologia | <exibir> Tem tecnologia
```

**Resultado esperado:**

```text
Tem programação
```

O sistema identifica quais palavras estão presentes no conteúdo da variável.

Isso permite desenvolver ferramentas de:
- Identificação de palavras-chave.
- Classificação textual.
- Pesquisa de informações.
- Análise de comentários e mensagens.

## 7. Conclusão

A RydenScript v17.1.0 amplia o uso da linguagem para além da execução tradicional de comandos.

Com `:tiver`, `:for` e `:prioridade`, o desenvolvedor pode construir sistemas baseados em interpretação de informações, classificação textual e regras de decisão.

A atualização estabelece uma base para o desenvolvimento de projetos de inteligência artificial simbólica e análise de dados dentro do ecossistema RydenScript.

---

**RydenScript v17.1.0 — MaiomCorp**  
*Programação, interpretação e inteligência baseada em regras.*

# RydenScript Studio v17.2.0
## Documentação oficial

**MaiomCorp — Daniel Saldanha**

A versão 17.2.0 do RydenScript Studio amplia os recursos de interpretação, reconhecimento de código e construção de interfaces. Esta atualização permite trabalhar com padrões personalizados, analisar textos e criar editores de código utilizando a própria linguagem.

---

# 1. Operador `:code`

O operador `:code` permite reconhecer e capturar trechos de código a partir de um padrão definido pelo programador.

Diferentemente de um reconhecimento limitado a comandos específicos, ele pode trabalhar com diferentes sintaxes, inclusive com a própria sintaxe RydenScript.

### Sintaxe

```ryd
<se> variavel:code = PADRAO("/\") | :valorId: destino
```

- `variavel`: variável que contém o código analisado.
- `:code`: ativa o reconhecimento de padrão.
- `PADRAO`: trecho que deve ser reconhecido.
- `/\`: delimitadores da área que será capturada.
- `:valorId:`: define o identificador que receberá o conteúdo capturado.

### Exemplo com print

```ryd
<textbox> Digite código <textbox> Id: codigo

<function> Compilar |
<v> codigo | ^codigo^

<se> codigo:code = print("/\") | :valorId: valorprint
<se> codigo:tiver = print | <p> ^valorprint^ <p>
|
```

Se o usuário digitar:

```text
print("Olá RydenScript")
```

O padrão captura o conteúdo correspondente para a variável `valorprint`.

### Exemplo com a própria sintaxe RydenScript

```ryd
<se> codigo:code = <exibir> /\ | :valorId: mensagem
```

Isso permite criar interpretadores personalizados para diferentes linguagens.

---

# 2. Operador `:tiver`

O operador `:tiver` verifica se uma variável contém determinado texto.

### Sintaxe

```ryd
<se> variavel:tiver = texto | comando
```

### Exemplo

```ryd
<v> frase | "A programação evolui muito"

<se> frase:tiver = programação | <exibir> Encontrou programação!
```

O reconhecimento não depende de letras maiúsculas ou minúsculas.

Também permite reconhecer palavras ou trechos dentro de frases maiores.

---

# 3. Operador `pergunta:ligar`

O operador `pergunta:ligar` permite combinar termos obrigatórios em uma condição.

O caractere `&` representa a necessidade de encontrar todos os termos definidos.

### Exemplo

```ryd
<se> pergunta:ligar = ajuda & programação | <exibir> Posso ajudar com programação!
```

Nesse exemplo, a condição exige que os dois termos estejam presentes.

A ordem dos termos não altera a condição.

Se um dos termos estiver ausente, a condição não será executada.

---

# 4. `<textbox>` — Editor de texto

O componente `<textbox>` recebeu suporte a dois modos de edição:

- `linha`: campo de texto de uma única linha.
- `bloco`: área de texto multilinha, semelhante ao Bloco de Notas.

### Modo linha

```ryd
<textbox> Digite seu nome <textbox> Id: nome | modo: linha
```

### Modo bloco

```ryd
<textbox> Digite seu código <textbox> Id: codigo | modo: bloco
```

O modo bloco permite escrever textos com várias linhas e utilizar a tecla Enter.

## 4.1. Parâmetros de dimensão

Agora é possível definir a largura e a altura individualmente.

| Parâmetro | Função |
|---|---|
| `largura` | Define a largura do componente. |
| `altura` | Define a altura do componente. |
| `modo` | Define o modo de edição. |

Exemplo:

```ryd
<textbox> Digite código RydenScript <textbox> Id: codigo | altura: 200px | largura: 300px | modo: bloco
```

## 4.2. Parâmetros visuais

O componente também permite configurar:

| Parâmetro | Função |
|---|---|
| `cor` | Cor do texto. |
| `fundo` | Cor de fundo. |
| `fonte` | Família tipográfica. |
| `x` | Posição horizontal. |
| `y` | Posição vertical. |
| `tamanho` | Largura, mantendo compatibilidade com projetos antigos. |

Exemplo:

```ryd
<textbox> Código <textbox> Id: codigo | modo: bloco | largura: 500px | altura: 300px | fundo: green | fonte: Consolas
```

---

# 5. Criação de editores com RydenScript

Com o modo bloco, os componentes de interface e os recursos de páginas e conjuntos, é possível criar ambientes de edição dentro de projetos RydenScript.

### Exemplo: editor com preview

```ryd
<page1>

<b> Executar <b> Onclick: Compilar

<textbox> Digite código RydenScript <textbox> Id: codigo | altura: 200px | largura: 300px | modo: bloco

<function> Compilar |
<v> codigo | ^codigo^
<f> pagina page2

<conjunto>
^codigo^
<conjunto> Id: preview
|

<function> apagar |
<f> excluircomponente "preview"
<f> pagina page1
|

<page2>

<b> Voltar <b> page1 | Onclick: apagar
```

Esse exemplo apresenta uma estrutura de editor com duas páginas:

1. Página de edição: recebe o código digitado.
2. Página de visualização: apresenta o conteúdo inserido no conjunto `preview`.

**Observação:** a inserção do código no conjunto não significa, por si só, que ele será interpretado como um novo programa. Para executar código dinamicamente, é necessário integrá-lo ao interpretador.

---

# 6. Compatibilidade

A atualização preserva a proposta de compatibilidade com projetos anteriores.

- O modo padrão do `<textbox>` continua sendo `linha`.
- O parâmetro antigo `tamanho` continua disponível.
- O operador `:tiver` permanece disponível.
- Os padrões personalizados do `:code` permitem ampliar os interpretadores criados pelos programadores.

---

# 7. Resumo da versão 17.2.0

| Recurso | Descrição |
|---|---|
| `:code` | Reconhecimento e captura de padrões de código. |
| `:tiver` | Reconhecimento de texto contido em variáveis. |
| `pergunta:ligar` | Combinação de termos obrigatórios com `&`. |
| `modo: linha` | Campo de texto de uma linha. |
| `modo: bloco` | Editor de texto multilinha. |
| `largura` | Controle da largura do textbox. |
| `altura` | Controle da altura do textbox. |
| Editores próprios | Possibilidade de criar ambientes de edição usando RydenScript. |

---

# Conclusão

O RydenScript Studio v17.2.0 amplia as possibilidades de criação de sistemas, interpretadores e ferramentas desenvolvidas dentro da própria linguagem.

Com reconhecimento de padrões, análise textual e edição multilinha, o RydenScript avança em direção à criação de ferramentas capazes de trabalhar com sua própria sintaxe.

**RydenScript Studio v17.2.0 — Desenvolvendo ferramentas com a própria linguagem.**

MaiomCorp © 2026.

# RydenScript Studio v17.3.0
## Documentação oficial

# RydenScript v17.3.0

**Desenvolvido por:** Daniel Saldanha Palheta Arraes  
**Organização:** MaiomCorp  
**Tipo:** Linguagem de programação  
**Versão:** 17.3.0

---

## 1. Sobre a versão

A RydenScript v17.3.0 é uma atualização que aprimora o gerenciamento de componentes e introduz um sistema de armazenamento persistente para elementos `<conjunto>`.

O objetivo é permitir que programadores salvem alterações em conjuntos e recuperem essas alterações quando a página for carregada novamente.

## 2. StorageComponente

O `storagecomponente` é um recurso que permite salvar um elemento `<conjunto>` no armazenamento local do navegador.

### Sintaxe

```ryd
<f> storagecomponente salvar "ID"
```

- `storagecomponente`: identifica o sistema de armazenamento.
- `salvar`: executa a operação de salvamento.
- `"ID"`: identifica o conjunto que será armazenado.

### Exemplo

```ryd
<page1>
<fundo> LightBlue

<conjunto>
<t> Olá Mundo <t>
<b> Clique aqui <b>
<conjunto> Id: painel

<f> storagecomponente salvar "painel"
```

Nesse exemplo, o conjunto identificado como `painel` será armazenado.

## 3. Persistência de componentes

O sistema utiliza o `localStorage` do navegador para guardar os dados do conjunto.

Isso permite preservar o estado armazenado mesmo após recarregar a página, respeitando a origem e o armazenamento do navegador.

## 4. Validação de conjuntos

O StorageComponente possui verificações para impedir operações indevidas.

Suas regras incluem:

- Somente elementos `<conjunto>` podem ser salvos.
- O ID precisa identificar um conjunto existente.
- A restauração exige que o ID exista no código atual.
- O elemento atual precisa ser um `<conjunto>`.
- O elemento armazenado também precisa ser um `<conjunto>`.

## 5. Proteção contra componentes inexistentes

Uma das principais correções da v17.3.0 é impedir que conjuntos apagados sejam recriados automaticamente durante a restauração.

Se o ID não existir no documento atual, o sistema simplesmente ignora aquele registro.

Isso evita que componentes antigos continuem reaparecendo mesmo depois de terem sido removidos do código.

## 6. Compatibilidade

O StorageComponente foi desenvolvido para trabalhar com elementos `<conjunto>` do RydenScript.

Não deve ser utilizado como mecanismo de armazenamento de componentes individuais, como `<t>`, `<b>` ou `<p>`.

## 7. Objetivo da v17.3.0

A versão 17.3.0 busca oferecer maior controle sobre os componentes criados pelos programadores, permitindo armazenamento persistente sem comprometer a estrutura atual da página.

---

**RydenScript v17.3.0**

*Uma linguagem criada para dar liberdade à criação de outras linguagens.*

**MaiomCorp — Desenvolvimento independente.**


# RydenScript — Dicas e Gambiarras

Repositório de dicas, truques e soluções alternativas para desenvolvedores RydenScript.

## Dica 1 — Reutilização de funções com `<function>`

Se sua função estiver sendo chamada por meio de um botão (`<b>`) e apresentar erros ao ser executada mais de uma vez, utilize esta dica.

**Como resolver:**

1. Atribua um `Id` ao botão, por exemplo `btn`.
2. Dentro da função (`<function>`), adicione o seguinte comando:

```rydenscript
<f> excluircomponente "btn"
```

**Resultado:**

Após fazer isso, sua função poderá ser executada repetidamente.

O botão será excluído e gerado automaticamente pelo RydenScript, permitindo novas execuções e evitando o acúmulo dos botões anteriores.

**Observação:** esta técnica é importante para funções acionadas por botões que precisam permitir múltiplas execuções.


## Dica 2 — Separação de componentes com `<p>`

Esta dica é geralmente utilizada nas versões antigas do RydenScript, quando ainda não existiam parâmetros de coordenadas para componentes, como `X` e `Y`.

**Como funciona:**

Se dois componentes estiverem aparecendo na mesma linha, adicione um comando `<p>` entre eles para criar uma quebra de linha e separá-los.

**Exemplo antes:**

```rydenscript
<textbox> <textbox>
<textbox> <textbox>
<b> btn <b>
```

**Exemplo depois:**

```rydenscript
<textbox>
<p>
<textbox>
<p>
<textbox>
<p>
<textbox>
<p>
<b> btn <b>
```

**Resultado:**

O comando `<p>` separa os componentes, fazendo com que cada um fique em uma linha diferente.

**Observação:** essa técnica é especialmente útil em projetos desenvolvidos nas versões antigas do RydenScript, que não possuíam posicionamento individual por coordenadas.

## Dica 3 — Criando animações com `<pausa>` e `<alterarcomponente>`

Se você deseja criar animações no RydenScript, mas ainda não existe uma biblioteca de animação específica para o que deseja fazer, utilize `<pausa>` junto com a biblioteca `<f> alterarcomponente`.

**Como funciona:**

Você pode alterar as propriedades de um componente após determinado intervalo de tempo, criando movimentos e mudanças visuais.

**Exemplo:**

```rydenscript
<t> Texto <t> x: 10px | Id: texto
<pausa> 1000
<f> alterarcomponente "texto": <t> Texto <t> x: 90px | Id: texto
```

**Explicação:**

1. O RydenScript cria um texto com o `Id` chamado `texto`.
2. Sua coordenada inicial `X` é de 10 pixels.
3. O comando `<pausa> 1000` aguarda 1000 milissegundos (1 segundo).
4. A biblioteca `alterarcomponente` recria o texto com a coordenada `X` alterada para 90 pixels.

**Resultado:**

O texto muda de posição, passando de X = 10px para X = 90px.

**Observação:** essa técnica permite criar animações simples utilizando os próprios recursos do RydenScript, sem depender de uma biblioteca de animação dedicada.

## Dica 4 — Atribuindo Id a componentes com `<conjunto>`

Esta dica é muito útil quando você deseja alterar ou excluir um componente que não permite atribuir um `Id` diretamente.

**Exemplo:**

Um `<iframe>` não permite atribuir um `Id` diretamente:

```rydenscript
<iframe> url "..." <iframe>
```

**Como resolver:**

Utilize `<conjunto>` para envolver o componente e atribuir um identificador ao conjunto:

```rydenscript
<conjunto>
<iframe> url "..." <iframe>
<conjunto> Id: iframe
```

**Resultado:**

Agora você pode utilizar o `Id` `iframe` para manipular o conjunto, permitindo excluir ou alterar o componente que está dentro dele.

**Observação:** com `<conjunto>`, você pode atribuir um `Id` a praticamente qualquer componente ou conteúdo do RydenScript, mesmo quando ele não permite receber um identificador diretamente.

# RydenScript Studio v18.0.0
## Documentação oficial

**Desenvolvido por:** Daniel Saldanha Palheta Arraes  
**Projeto:** MaiomCorp  
**Versão:** 18.0.0

---

# 1. Sobre a versão

O RydenScript Studio v18.0.0 é uma atualização focada no aprimoramento do ambiente de desenvolvimento, na correção de problemas do interpretador e na implementação de ferramentas para identificação de erros no código.

O objetivo é tornar o desenvolvimento com RydenScript mais organizado, confiável e acessível.

# 2. Error Checker

Uma das principais novidades da versão 18.0.0 é o **RydenScript Error Checker**, sistema responsável por analisar o código-fonte e identificar possíveis erros antes da compilação.

O verificador realiza uma análise independente do processo de execução do programa.

## 2.1. Verificação de sintaxe

Identifica problemas na estrutura das tags e possíveis erros de sintaxe.

Exemplo de código inválido:

```html
<>
```

Mensagem apresentada:

```text
Erro RydenScript — Sintaxe
Tag incompleta ou sintaxe de tag inválida.
Linha 1
```

## 2.2. Verificação de IDs

Identifica declarações duplicadas de IDs no código.

Exemplo:

```html
<conjunto> Id: painel
<conjunto> Id: painel
```

Mensagem apresentada:

```text
Erro RydenScript — ID
ID "painel" declarado mais de uma vez.
Linha 2
```

## 2.3. Exibição de erros

Os erros encontrados são apresentados diretamente no Preview do Studio.

Cada mensagem informa:
- Categoria do erro.
- Descrição do problema.
- Número da linha correspondente.

Quando são encontrados erros, a compilação é interrompida para evitar a execução de um código com problemas identificados pelo verificador.

# 3. Melhorias planejadas para o Error Checker

O sistema possui uma estrutura preparada para receber novas verificações independentes:

1. Verificação de tags desconhecidas.
2. Verificação de fechamento de tags.
3. Verificação de IDs.
4. Verificação de componentes.
5. Verificação de funções.
6. Verificação de sintaxe.
7. Verificação de comandos.
8. Verificação de estruturas.

As verificações adicionais serão implementadas progressivamente.

# 4. Objetivos da versão 18.0.0

- Aprimorar o editor de código.
- Melhorar a experiência de desenvolvimento.
- Corrigir problemas do interpretador RydenScript.
- Implementar um sistema de identificação de erros.
- Aprimorar o funcionamento do Preview.
- Tornar o Studio mais organizado e confiável.

# 5. Importância da atualização

A versão 18.0.0 representa uma evolução do RydenScript Studio: além de permitir escrever e executar programas, o ambiente começa a oferecer ferramentas próprias para ajudar o desenvolvedor a encontrar e corrigir problemas no código.

---

**RydenScript — MaiomCorp**

*Uma linguagem criada para desenvolver outras possibilidades.*


---
## 📈 Histórico de Versões

| Versão | Principais Novidades |
| :--- | :--- |
| **v1.0.0** | Lançamento inicial, foco em tags básicas e leveza extrema. |
| **v2.0.0** | Introdução do sistema P2P e menus de navegação dinâmicos. |
| **v3.0.0** | Suporte a posicionamento absoluto (X/Y) e estilização avançada. |
| **v4.0.0** | Evolução do motor `bloco2D`, interatividade por clique e ecossistema self-hosted. |
| **v5.0.0** |RydenScript virou um magico , trazendo mais automação com a sua cartola e utilizando PowerShell. |
| **v6.0.0** |RydenScript Resolveu melhorar seu proprio visual , Trazendo mais Leveza e Otimização. |
| **v7.0.0** |RydenScript Trouxe mais Bibliotecas ao `<f>` e mais Comandos ao `<RS>`  |
| **PWA** |RydenScript Ficou mais Compatível com varios Sistemas operacionais e agora disponivel Tambem para Mobile , link Oficial : https://maiomcorp-oss.github.io/RydenScriptPWA/ |
| **v7.0.1** |RydenScript arrumou um bug no <RS> que não permitia quebras de linhas e nivel de caracteres altos em Add_click e Add_tick |
| **v7.0.2** | o RydenScript atualizou a biblioteca Bloco 2D agora podendo aplicar JavaScript nas paginas, por meio da palavra Extra `Execute`, tutorial de como usar no proprio Release da v7.0.2|
| **v8.0.0** | A versão mais robusta em que foi adicionado diversos comandos uteis de automação ao <RS> acompanhado de duas coisas muito importantes na programação, o `Function` e o `Switch`. |
| **v9.0.0** |o RydenScript não depende do Msedge instalado pois agora tem o arquivo especifico necessário em sua pasta explicação no release. |
| **v10.0.0** |Novas variaveis para Operações matematica e logica de programação, as Novidades estão no Release do RydenScript v10.0.0 |
| **v11.0.0** | Atualização de Desempenho e de Documentação das Bibliotecas.|
| **v12.0.0** | Configuração de idioma, título, favicon, fundo e ajuste automático de tela.|
| **v0.1.0** | Não é uma versão do RydenScript, e sim um curso para iniciantes em RydenScript desenvolvido em RydenScript. |
| **v12.1.0** | Adiciona a importação de arquivos .ryd, permitindo carregar e compilar projetos criados em outros editores, além de salvar o código-fonte na extensão oficial do RydenScript.|
| **v13.0.0** | Essa atualização adicionou bastantes funcionalidades de logica de programação como dados,listas,repetição,pausa, e limpeza de saída.|
| **v13.1.0** | Adicionando (input) a `<v>` novamente |
| **v13.2.0** | Esta atualização Adicionou (Syntax Highlighting).|
| **v13.3.0** | Esta atualização Adicionou (IntelliSense).|
| **v14.0.0** | Esta atualização Adicionou (Debugger).|
| **v15.0.0** | Introdução do sistema de funções <function>, integração com eventos Onclick, interpretador compartilhado, execução dinâmica na página atual e compartilhamento de variáveis entre funções.|
| **v15.1.0** | Adição das bibliotecas dinâmicas excluircomponente, alterarcomponente e Alert. Extensão dos identificadores Id para <f>, <p>, <t> e <b>, permitindo manipular componentes durante a execução.|
| **v15.2.0** | Introdução da tag <textbox>, com opções de personalização, recuperação de valores por ^ID^ e integração com <v> para realizar operações matemáticas utilizando dados inseridos pelo usuário.|
| **v15.3.0** | Aprimoramento da verificação de código com existido e executado, debugger com indicação visual de erros e evolução da exportação, incorporando o mecanismo de execução aos projetos HTML e preservando título, idioma e ícone.|
| **v16.0.0** | Introdução de `<conjunto>`, manipulação dinâmica de componentes e evolução do `bloco2D` com arredondamento e rotação. |
| **v16.1.0** | Melhorias nos componentes, funções, controle de tempo e criação de animações sequenciais. |
| **v16.2.0** | Correções no sistema de variáveis `<v>` e implementação de `input` para entrada de dados. |
| **v16.3.0** | Expansão do Debugger, reconhecimento de bibliotecas, novas tags e comandos especiais. |
| **v17.0.0** | Evolução do sistema de execução, permitindo chamar funções com <exibir>, executar comandos diretamente com <se> e acessar valores de variáveis por identificadores usando ^id^. |
| **v17.1.0** | Aprimoramento da interpretação e análise de textos com os operadores :tiver, :for e :prioridade, permitindo reconhecimento de palavras-chave, classificação de informações e criação de sistemas de inteligência artificial baseados em regras. |
| **v17.2.0** | Introdução do reconhecimento e captura de padrões de código com :code, combinação de termos com pergunta:ligar e melhorias no <textbox>, incluindo edição multilinha, largura e altura personalizadas. |
| **v17.3.0** | Introdução do storagecomponente, sistema de armazenamento persistente para elementos <conjunto>, com validação de IDs e proteção contra a restauração de componentes inexistentes. |
| **v18.0.0** | Implementação do Verificador de Erros, com análise de sintaxe, identificação de IDs duplicados e exibição de erros no Preview durante o processo de compilação. |






# 🛡️ RydenScript — Mitos e Equívocos

## ❌ Defeitos que você pode imaginar que o RydenScript tem, mas não deve presumir que existam

O **RydenScript** é um projeto independente que busca simplificar o desenvolvimento de aplicações por meio de uma sintaxe própria e recursos baseados em tecnologias como PowerShell, HTML, CSS e JavaScript.

Algumas críticas comuns feitas a linguagens de programação simples ou a projetos independentes não devem ser automaticamente aplicadas ao RydenScript. Cada característica precisa ser avaliada com base no funcionamento real do projeto.

### ⚡ 1. Perda de desempenho (Performance)

**Equívoco:** Uma linguagem simples necessariamente apresenta baixo desempenho, consome muita memória ou depende de uma máquina virtual pesada.

**Realidade:** A simplicidade da sintaxe não determina, por si só, o desempenho de uma linguagem. O desempenho do RydenScript depende de sua implementação, das tecnologias utilizadas e das operações executadas. Como o projeto utiliza PowerShell e tecnologias web, o custo de cada operação depende também dessas plataformas.

### 🐞 2. Dificuldade de depuração (Debugging)

**Equívoco:** Uma sintaxe flexível sempre resulta em mensagens de erro vagas e dificulta a localização de problemas.

**Realidade:** A qualidade da depuração depende de como o interpretador, o compilador e os mecanismos de tratamento de erros foram implementados. Uma linguagem pode oferecer uma sintaxe simples sem necessariamente dificultar a identificação de falhas.

### 🔧 3. Erros em tempo de execução (Runtime Errors)

**Equívoco:** Uma linguagem que facilita a escrita de código inevitavelmente apresenta mais erros durante a execução.

**Realidade:** Erros em tempo de execução podem ocorrer em qualquer linguagem. Sua frequência depende de fatores como validações, tratamento de exceções, lógica do programa e comportamento das tecnologias utilizadas. A simplicidade da sintaxe não significa, por si só, maior risco de falhas.

### 📚 4. Falta de ecossistema e bibliotecas

**Equívoco:** Por ser um projeto independente, o RydenScript não pode aproveitar bibliotecas ou recursos de outras tecnologias.

**Realidade:** O RydenScript utiliza tecnologias existentes, como PowerShell, HTML, CSS e JavaScript, que possuem seus próprios recursos e ecossistemas. A integração com essas tecnologias pode ampliar as possibilidades do projeto. Entretanto, a disponibilidade de bibliotecas depende da compatibilidade com a implementação e a plataforma utilizada.

### 🧩 5. Ambiguidade sintática

**Equívoco:** Uma linguagem que utiliza comandos e estruturas mais simples ou próximos da linguagem humana necessariamente apresenta regras ambíguas.

**Realidade:** Uma sintaxe própria pode ser simples e consistente quando suas regras são bem definidas. O comportamento de cada comando depende de como ele é reconhecido e processado pelo interpretador ou compilador do RydenScript.

---

## 🎯 Conclusão

O RydenScript não deve ser avaliado apenas com base em suposições sobre linguagens simples ou projetos independentes.

**Cada característica deve ser analisada de acordo com o código, a arquitetura, os testes e os recursos realmente implementados.**

O objetivo do RydenScript é oferecer uma maneira acessível e prática de desenvolver aplicações, aproveitando tecnologias existentes e mantendo sua própria identidade como projeto independente.

> **RydenScript — simplicidade na escrita, possibilidades no desenvolvimento.**

# 🚀 RydenScript — Benefícios e Diferenciais

O **RydenScript** é uma linguagem e um projeto independente desenvolvido para tornar a criação de aplicações mais direta, lógica e acessível.

Utilizando tecnologias como PowerShell, HTML, CSS e JavaScript, o RydenScript combina uma sintaxe própria com recursos específicos para facilitar o desenvolvimento.

## ⚡ 1. Leveza

O RydenScript possui uma distribuição compacta, com apenas algumas centenas de KB nas versões mencionadas pelo desenvolvedor.

- Projeto pequeno e fácil de distribuir.
- Na versão web, utiliza o navegador como ambiente de execução.
- Não exige necessariamente a instalação de um ambiente de desenvolvimento completo para utilizar a versão web.

Sua proposta é oferecer recursos de desenvolvimento sem transformar o próprio projeto em uma distribuição pesada.

## 🧩 2. Sintaxe direta e lógica

A simplicidade do RydenScript não significa possuir poucos comandos ou uma sintaxe limitada.

**Ser simples significa ser direto e lógico.**

A linguagem busca permitir que o programador compreenda o propósito do código e escreva instruções de maneira objetiva, sem precisar lidar com complexidade desnecessária.

- Sintaxe própria.
- Instruções diretas.
- Estruturas organizadas por finalidade.
- Foco na compreensão do código.

## 🐞 3. Facilidade para identificar erros

Na experiência do desenvolvedor, muitos erros no RydenScript são visualmente evidentes no próprio código, facilitando sua identificação.

Isso pode ajudar o programador a localizar problemas sem precisar enfrentar processos de depuração excessivamente complicados.

A facilidade de encontrar um erro depende do tipo de problema e do comportamento do programa, mas a clareza do código é uma vantagem importante para o desenvolvimento.

## 📚 4. Mais de 40 bibliotecas específicas

O RydenScript conta, segundo o desenvolvedor, com mais de 40 bibliotecas voltadas a finalidades específicas.

Essa organização permite separar recursos por função e oferecer ferramentas direcionadas a diferentes necessidades.

Em vez de concentrar tudo em uma única estrutura genérica, o projeto disponibiliza recursos especializados para suas diferentes áreas de utilização.

## 🖥️ 5. Integração com tecnologias existentes

O RydenScript aproveita tecnologias já estabelecidas, incluindo:

- **PowerShell:** automação e integração com recursos do Windows.
- **HTML:** estruturação de conteúdo web.
- **CSS:** estilização de interfaces.
- **JavaScript:** lógica e interatividade em aplicações web.

Essa combinação permite aproveitar recursos existentes sem precisar reinventar todas as partes necessárias para desenvolver aplicações.

## 🌐 6. Possibilidades para diferentes plataformas

O projeto possui uma vertente web e uma versão PWA, voltadas a ampliar as possibilidades de utilização em diferentes ambientes.

A compatibilidade concreta depende dos recursos utilizados e das tecnologias exigidas por cada versão.

A proposta é aproveitar o navegador e as tecnologias web para facilitar o acesso ao projeto em plataformas compatíveis.

## 🛠️ 7. Desenvolvimento independente

O RydenScript é um projeto independente, desenvolvido com ferramentas acessíveis e tecnologias conhecidas.

Seu desenvolvimento demonstra que é possível criar uma linguagem com identidade própria sem depender necessariamente de grandes equipes ou de ferramentas profissionais complexas.

O projeto também permite experimentar ideias, criar recursos e desenvolver soluções de acordo com suas próprias necessidades.

## 🎯 8. Recursos para diferentes necessidades

O RydenScript não se limita à ideia de escrever poucas linhas de código. Sua proposta combina uma sintaxe direta com recursos voltados a diferentes tarefas.

A quantidade de comandos e bibliotecas não é, por si só, um obstáculo à simplicidade. O importante é como esses recursos são organizados e como o programador interage com eles.

## 🏁 Conclusão

O RydenScript reúne características que fazem parte de sua proposta de desenvolvimento:

- Distribuição compacta.
- Sintaxe direta e lógica.
- Facilidade de leitura do código.
- Mais de 40 bibliotecas específicas, segundo o desenvolvedor.
- Aproveitamento de tecnologias existentes.
- Possibilidades de utilização por meio da web.
- Desenvolvimento independente.

**O diferencial do RydenScript não é simplesmente ter menos código ou menos comandos. É buscar uma maneira direta, lógica e acessível de desenvolver aplicações, mantendo seus próprios recursos e sua identidade.**

---

*RydenScript — código direto, lógica clara e desenvolvimento independente.*



dicas: use sua criatividade e genialidade para conseguir fazer coisas complexas de jeito facil com os recursos existentes, 
exemplo1: alterne em paginas para diferentes estados, 
exemplo2: preocure ser mais curioso e testando diferentes bibliotecas
exemplo3: use a sua criatividade e tente fazer gambiarras para fazer oque você deseja mesmo não tento comando especifico, assim como no Bloco2D.

---

## 👨‍💻 Autor

Desenvolvido com ☕ e dedicação por **Daniel Saldanha**.
Inspirado na simplicidade e no poder da web moderna.
---
*RydenScript - Transformando código em brincadeira de criança.*

#RydenScript #programinglanguage #programação #tecnologia
