# Estrutura do Código do Streamly

## Visão Geral

O Streamly é um sistema simples desenvolvido em Python puro, sem o uso de funções definidas pelo usuário (def). O código é estruturado de forma linear e utiliza estruturas de dados básicas como listas e dicionários para gerenciar o catálogo de filmes.

## Componentes Principais

### 1. Inicialização de Dados

```python
# Lista de filmes disponíveis inicialmente
filmes_disponiveis = [
    "Vingadores: Ultimato",
    "O Poderoso Chefão",
    # ... outros filmes
]

# Dicionário para armazenar filmes alugados e seus prazos
filmes_alugados = {}
```

Esta seção inicializa as duas estruturas de dados principais:
- `filmes_disponiveis`: Uma lista que armazena os nomes dos filmes disponíveis para aluguel
- `filmes_alugados`: Um dicionário que armazena os filmes alugados (chave) e seus prazos em dias (valor)

### 2. Loop Principal

```python
# Loop principal do programa
while True:
    print("\n===== STREAMLY - LOCADORA DE FILMES ONLINE =====\n")
    print("1. Listar filmes disponíveis")
    print("2. Alugar um filme")
    print("3. Devolver um filme")
    print("4. Sair do sistema")
    
    try:
        opcao = int(input("\nEscolha uma opção: "))
        
        # Código para cada opção...
        
    except ValueError:
        print("\nEntrada inválida. Por favor, digite um número.\n")
```

O loop principal:
- Exibe o menu de opções
- Captura a escolha do usuário
- Trata exceções para entradas inválidas
- Direciona o fluxo para a funcionalidade escolhida

### 3. Listagem de Filmes

```python
# Opção 1: Listar filmes disponíveis
if opcao == 1:
    print("\n===== FILMES DISPONÍVEIS =====\n")
    if not filmes_disponiveis:
        print("Não há filmes disponíveis no momento.")
    else:
        for i, filme in enumerate(filmes_disponiveis, 1):
            print(f"{i}. {filme}")
        print()
```

Esta seção:
- Verifica se há filmes disponíveis
- Utiliza `enumerate()` para criar uma lista numerada
- Exibe cada filme com seu número correspondente

### 4. Aluguel de Filmes

```python
# Opção 2: Alugar um filme
elif opcao == 2:
    # Código para alugar um filme...
    # Inclui listagem, seleção, definição de prazo e atualização das estruturas de dados
```

Esta seção:
- Lista os filmes disponíveis
- Captura a escolha do usuário
- Solicita o prazo de aluguel
- Remove o filme da lista de disponíveis
- Adiciona o filme ao dicionário de alugados

### 5. Devolução de Filmes

```python
# Opção 3: Devolver um filme
elif opcao == 3:
    # Código para devolver um filme...
    # Inclui listagem dos alugados, seleção, cálculo de multa e atualização das estruturas de dados
```

Esta seção:
- Lista os filmes alugados
- Captura a escolha do usuário
- Solicita o tempo real de uso
- Calcula multa por atraso (se houver)
- Remove o filme do dicionário de alugados
- Adiciona o filme de volta à lista de disponíveis

### 6. Saída do Sistema

```python
# Opção 4: Sair do sistema
elif opcao == 4:
    print("\nObrigado por usar o sistema de locadora de filmes Streamly!")
    print("Volte sempre!\n")
    break
```

Esta seção:
- Exibe uma mensagem de despedida
- Encerra o loop principal com `break`

## Estruturas de Dados Utilizadas

### Listas

O sistema utiliza listas para:
- Armazenar os filmes disponíveis (`filmes_disponiveis`)
- Converter as chaves do dicionário em uma lista para exibição numerada (`filmes_alugados_lista = list(filmes_alugados.keys())`)

### Dicionários

O sistema utiliza um dicionário para:
- Armazenar os filmes alugados e seus prazos (`filmes_alugados`)
- A chave é o nome do filme e o valor é o número de dias do aluguel

## Tratamento de Exceções

O código utiliza blocos `try-except` para capturar e tratar exceções do tipo `ValueError`, que ocorrem quando o usuário insere texto em campos que esperam números.