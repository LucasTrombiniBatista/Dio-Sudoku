# Sudoku de terminal

Jogo de Sudoku em linha de comando, feito em Java no bootcamp **Java Básico da DIO**. Sem dependência externa: só `Scanner` e streams, para exercitar enum, orientação a objetos e tratamento de entrada.

## Como jogar

O tabuleiro começa com as casas fixas vindas dos argumentos, no formato `coluna,linha;valor,fixa`. Depois o menu fica em loop:

```
1 - Iniciar um novo Jogo
2 - Colocar um novo número
3 - Remover um número
4 - Visualizar jogo atual
5 - Verificar status do jogo
6 - Limpar jogo
7 - Finalizar jogo
8 - Sair
```

O status (`Não iniciado`, `Em andamento`, `Completo`) é derivado do tabuleiro: `Board.getStatus()` olha quais casas ainda estão vazias e `hasErrors()` compara o valor atual com o esperado. Casas fixas não aceitam alteração.

## Rodar

```bash
javac -d bin $(find src -name '*.java')
java -cp bin dio.Main "0,0;5,true" "1,0;3,true" "0,1;6,true"
```

Sem argumentos, o tabuleiro começa vazio (`0,false` em todas as casas) e você pode preencher ao vivo.

## Estrutura

- `src/dio/Main.java` — menu, leitura de entrada e fluxo do jogo
- `src/dio/model/` — `Board`, `Space` (valor esperado, valor atual, fixa) e `GameStatusEnum`
- `src/dio/util/BoardTemplate.java` — o desenho ASCII do tabuleiro 9×9

> Projeto de estudo do bootcamp Java da DIO.
