# Web Summit - Manipulação do DOM, Arrays e Filtros

## Objetivo
O objetivo deste trabalho é aprender a gerar conteúdos HTML através de dados JavaScript e criar uma listagem de oradores com pesquisa e filtros em tempo real.

## Exercício 1 - Arrays e métodos
- Criar um array com pelo menos seis oradores fictícios.
- Utilizar três áreas temáticas diferentes.
- Apresentar os nomes com `forEach()`.
- Criar um array de empresas com `map()`.
- Selecionar os oradores de IA com `filter()`.

## Exercício 2 - Cartões dinâmicos
- Criar uma função para apresentar os oradores em cartões.
- Mostrar o nome, a empresa e a área temática.
- Utilizar `createElement()`, `textContent`, `append()` e `classList`.
- Evitar cartões duplicados.

## Exercício 3 - Pesquisa e filtros
- Criar um campo de pesquisa por nome.
- Criar um filtro por área temática.
- Combinar a pesquisa com os filtros.
- Mostrar o número de resultados.
- Apresentar uma mensagem quando não existirem resultados.
- Adicionar um botão para limpar os filtros.

## Exercício 4 - Desafio de autonomia
- Gerar automaticamente as opções do seletor.
- Utilizar `map()` e `Set`.
- Evitar temas repetidos.
- Manter a opção "Todas as áreas".
- Permitir pesquisar também pela empresa ou ignorar acentos.

### Código utilizado

```javascript
const temasUnicos = [...new Set(
    oradores.map(orador => orador.tema)
)];
