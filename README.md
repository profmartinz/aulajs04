# ⚡ Aula 04: Estruturas Condicionais, Métodos de String e Lógica do Chatbot

## Aula
**Aula 04 - Condicionais, Operadores Lógicos e Respostas Dinâmicas do Chatbot**

---

## Conteúdo da Aula

Nesta aula, avançamos na construção de uma lógica interativa em JavaScript, focando em **tomada de decisão, validação de entradas e comparação de dados**. Aprendemos a tratar cenários de envio de campos vazios, diferenciar níveis de igualdade entre tipos, identificar termos-chave usando métodos de string e encadear estruturas de controle para gerar respostas dinâmicas no DOM.

### 🎯 Tópicos Abordados:
1. **Validação de Entrada:** Uso de `if` e retorno antecipado (`return`) para impedir o processamento de textos em branco.
2. **Operadores de Comparação:** Diferença prática entre atribuição (`=`), igualdade simples (`==`) e igualdade estrita (`===`).
3. **Busca de Palavras-chave:** Utilização de `.includes()` para identificar subtenções dentro das mensagens digitadas.
4. **Operadores Lógicos:** Aplicação do operador OU (`||`) para agrupar múltiplas condições em uma mesma resposta.
5. **Cadeia Condicional Completa:** Estruturação de fluxos de resposta com `if`, `else if` e `else` (fallback).
6. **Integração com a Interface:** Exibição imediata da resposta gerada na tag HTML por meio da propriedade `.innerText`.

### 🚀 Códigos e Exemplos Práticos:

#### 1. Mapeamento e Captura de Evento
let resultado = document.querySelector("#resultado");

function processarEnvio() {
  let texto = input.value.toLowerCase().trim();

  // Validação de entrada vazia
  if (texto === "") {
    resultado.innerText = "Digite alguma coisa antes de enviar!";
    return;
  }

  let resposta = analisarTexto(texto);
  console.log("Resposta gerada:", resposta);

  resultado.innerText = resposta;
  input.value = "";
}

#### 2. Função de Análise e Decisão (Lógica do Chatbot)
function analisarTexto(texto) {
  // Saudações gerais
  if (texto.includes("oi") || texto.includes("olá")) {
    return "Olá! Seja bem-vindo";
  } 
  // Cumprimentos específicos
  else if (texto.includes("bom dia")) {
    return "Bom dia! ☀️";
  } 
  else if (texto.includes("boa tarde")) {
    return "Boa tarde! 🌤️";
  } 
  else if (texto.includes("boa noite")) {
    return "Boa noite! 🌙";
  } 
  // Informações do sistema
  else if (texto.includes("site")) {
    return "Este site foi desenvolvido com HTML, CSS e JavaScript.";
  } 
  // Menu de ajuda
  else if (texto.includes("ajuda")) {
    return "Você pode digitar palavras como: oi, bom dia, site...";
  } 
  // Mensagem padrão para entradas não reconhecidas
  else {
    return "Não entendi o que você quis dizer 😅";
  }
}

---

## Estrutura do Projeto

Abaixo está a organização dos arquivos do projeto e o mapeamento dos elementos no DOM:

meu-projeto/
│-- index.html        # Estrutura HTML com campo de entrada, botão e container de resposta
│-- style.css        # Estilização visual
└── script.js        # Regras de negócio, condicionais e manipulação de respostas

### Mapeamento dos Elementos no HTML

| Identificador / Seletor | Elemento no HTML | Descrição / Função |
| :--- | :--- | :--- |
| `#input` | `<input>` | Campo onde o usuário digita a mensagem para o chatbot |
| `#botao` | `<button>` | Dispara o fluxo de leitura, análise e resposta |
| `#resultado` | `<div>` | Área que exibe o retorno da função `analisarTexto()` |

---

## Como Executar o Projeto

1. **Estrutura dos Arquivos:**
   Certifique-se de importar o arquivo `script.js` no seu arquivo `index.html` (utilizando a tag `<script src="script.js" defer></script>`).

2. **Testando as Interações:**
   * Tente enviar o campo vazio para validar o aviso de atenção.
   * Digite "oi" ou "olá" para receber a saudação inicial.
   * Digite termos como "bom dia", "site" ou "ajuda" para ver a resposta associada.
   * Envie uma palavra aleatória para disparar a resposta de fallback ("Não entendi...").

3. **Verificação no Console:**
   * Abra a ferramenta de desenvolvedor (`F12`) e verifique no console se a mensagem "Resposta gerada:" é exibida antes da renderização no elemento visual.

---

👨‍🏫 Professor: MSc. Tiago Martins Ribeiro
📚 Disciplina: Desenvolvimento Web para I.A.
