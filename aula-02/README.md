# Aula 02 — Variáveis e constantes

Material complementar da série JavaScript do Zero, da Evolcron.

Nesta aula, aprendemos declaração, inicialização, atribuição, diferenças entre `let`, `const` e `var`, nomenclatura de variáveis e erros comuns.

## Arquivos

- [Projeto final](projeto-final/script.js): exemplo de controle de estoque apresentado na aula.
- [Projeto final da Aula 01](../aula-01/projeto-final/): HTML e CSS de apoio para executar o JavaScript no navegador.

## Como executar no navegador

1. Na página principal do repositório, clique em **Code → Download ZIP** e extraia o arquivo.
2. Faça uma cópia local da pasta `aula-01/projeto-final` e abra-a no Visual Studio Code.
3. Substitua o conteúdo de `script.js` nessa cópia pelo conteúdo de [script.js da Aula 02](projeto-final/script.js).
4. Salve o arquivo e abra `index.html` com Live Server.
5. Abra as ferramentas de desenvolvedor do navegador (F12 ou Control + Shift + I) e selecione **Console**.

Não é necessário modificar o HTML nem o CSS.

O console deverá mostrar, nesta ordem:

```text
Notebook
2500
15
13
2200
```

O exemplo é didático: os dados existem durante a execução do programa e não são armazenados permanentemente.

Se você já utiliza Node.js, também pode executar o arquivo diretamente em um terminal aberto na pasta `aula-02/projeto-final`:

```bash
node script.js
```

## Exercício de fixação

Use o projeto final como ponto de partida:

- Represente outro produto e escolha uma identificação.
- Altere os valores iniciais de estoque e preço.
- Simule a saída de unidades e a chegada de novos itens.
- Antes de executar, tente prever o valor que aparecerá no console.
- Avalie quais informações precisam de reatribuição para decidir entre `let` e `const`.

## Aula anterior

[JavaScript do Zero: Aprenda os Fundamentos | Aula 01](https://youtu.be/uPMdu1dg2vs)

**Evolcron — Conhecimento em constante evolução.**
