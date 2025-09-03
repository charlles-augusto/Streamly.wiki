# Como Usar o Streamly

## Iniciando o Sistema

Após [instalar o Streamly](./Instalacao.md), execute o programa com o comando:

```bash
python streamly.py
```

Você verá o menu principal do sistema:

```
===== STREAMLY - LOCADORA DE FILMES ONLINE =====

1. Listar filmes disponíveis
2. Alugar um filme
3. Devolver um filme
4. Sair do sistema

Escolha uma opção: 
```

## Navegando pelo Menu

### 1. Listar Filmes Disponíveis

Para ver todos os filmes disponíveis para aluguel:

1. Digite `1` no menu principal e pressione Enter
2. O sistema exibirá uma lista numerada de todos os filmes disponíveis

Exemplo:

```
===== FILMES DISPONÍVEIS =====

1. Vingadores: Ultimato
2. O Poderoso Chefão
3. Pulp Fiction
...
```

### 2. Alugar um Filme

Para alugar um filme:

1. Digite `2` no menu principal e pressione Enter
2. O sistema exibirá a lista de filmes disponíveis
3. Digite o número correspondente ao filme que deseja alugar
4. Informe por quantos dias deseja alugar o filme
5. O sistema confirmará o aluguel

> **Dica**: Se quiser cancelar a operação durante o processo, digite `0` quando solicitado o número do filme.

### 3. Devolver um Filme

Para devolver um filme alugado:

1. Digite `3` no menu principal e pressione Enter
2. O sistema exibirá a lista de filmes que você alugou
3. Digite o número correspondente ao filme que deseja devolver
4. Informe por quantos dias você ficou com o filme
5. O sistema calculará se há multa por atraso (R$ 2,00 por dia de atraso)
6. O filme será devolvido ao catálogo de disponíveis

### 4. Sair do Sistema

Para encerrar o programa:

1. Digite `4` no menu principal e pressione Enter
2. O sistema exibirá uma mensagem de despedida e será encerrado

## Tratamento de Erros

O Streamly possui tratamento para entradas inválidas:

- Se você digitar uma opção que não seja um número, o sistema informará "Entrada inválida"
- Se você digitar um número que não corresponda a uma opção válida, o sistema informará "Opção inválida"
- Se você tentar alugar um filme quando não há filmes disponíveis, o sistema informará a situação
- Se você tentar devolver um filme quando não há filmes alugados, o sistema informará a situação

## Exemplo de Uso Completo

1. Inicie o sistema
2. Digite `1` para ver os filmes disponíveis
3. Digite `2` para alugar um filme
4. Escolha o filme digitando seu número (ex: `3` para "Pulp Fiction")
5. Digite o número de dias para aluguel (ex: `3`)
6. Após alguns dias, digite `3` para devolver o filme
7. Escolha o filme para devolver
8. Informe quantos dias você realmente ficou com o filme
9. Verifique se há multa por atraso
10. Digite `4` para sair do sistema quando terminar