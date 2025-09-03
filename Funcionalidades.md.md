# Funcionalidades do Streamly

## Visão Geral das Funcionalidades

O Streamly oferece um conjunto de funcionalidades básicas que simulam o funcionamento de uma locadora de filmes online. Abaixo estão detalhadas as principais funcionalidades do sistema.

## 1. Listagem de Filmes

### Descrição
Exibe todos os filmes disponíveis para locação de forma numerada, facilitando a visualização do catálogo completo.

### Comportamento
- Mostra uma lista numerada de todos os filmes disponíveis
- Informa quando não há filmes disponíveis no catálogo
- Retorna ao menu principal após exibir a lista

### Implementação
```python
for i, filme in enumerate(filmes_disponiveis, 1):
    print(f"{i}. {filme}")
```

## 2. Aluguel de Filmes

### Descrição
Permite ao usuário escolher um filme disponível no catálogo e definir por quantos dias deseja alugá-lo.

### Comportamento
- Exibe a lista de filmes disponíveis
- Solicita que o usuário escolha um filme pelo número
- Solicita o período de aluguel em dias
- Remove o filme da lista de disponíveis
- Adiciona o filme ao dicionário de filmes alugados com o prazo
- Confirma o aluguel com uma mensagem de sucesso

### Validações
- Verifica se existem filmes disponíveis para alugar
- Valida se o número do filme escolhido é válido
- Verifica se o número de dias é um valor positivo

## 3. Devolução de Filmes

### Descrição
Permite ao usuário devolver um filme alugado, com cálculo automático de multa caso haja atraso na devolução.

### Comportamento
- Exibe a lista de filmes alugados pelo usuário
- Solicita que o usuário escolha um filme para devolver
- Pergunta por quantos dias o usuário ficou com o filme
- Calcula se houve atraso na devolução
- Aplica multa de R$ 2,00 por dia de atraso, se necessário
- Remove o filme da lista de alugados
- Adiciona o filme de volta à lista de disponíveis
- Confirma a devolução com uma mensagem de sucesso

### Validações
- Verifica se existem filmes alugados para devolver
- Valida se o número do filme escolhido é válido
- Verifica se o número de dias informado é um valor não negativo

## 4. Sistema de Multa

### Descrição
Calcula automaticamente multas por atraso na devolução dos filmes, cobrando R$ 2,00 por dia de atraso.

### Comportamento
- Compara o prazo de aluguel com o tempo real que o usuário ficou com o filme
- Calcula os dias de atraso (se houver)
- Multiplica os dias de atraso pelo valor da multa diária (R$ 2,00)
- Informa ao usuário o valor da multa a ser paga

### Implementação
```python
if dias_reais > dias_alugados:
    dias_atraso = dias_reais - dias_alugados
    multa = dias_atraso * 2.0
    print(f"\nVocê devolveu o filme com {dias_atraso} dias de atraso.")
    print(f"Multa a pagar: R$ {multa:.2f}")
else:
    print("\nFilme devolvido dentro do prazo. Obrigado!")
```

## 5. Tratamento de Erros

### Descrição
O sistema implementa tratamento de exceções para lidar com entradas inválidas do usuário, garantindo que o programa não seja interrompido por erros.

### Comportamento
- Captura exceções de tipo (ValueError) quando o usuário insere texto em vez de números
- Fornece mensagens de erro claras e informativas
- Permite que o usuário tente novamente após um erro
- Mantém o programa em execução mesmo após entradas inválidas