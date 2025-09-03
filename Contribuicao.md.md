# Contribuindo com o Streamly

## Como Contribuir

Agradecemos seu interesse em contribuir com o Streamly! Este guia ajudará você a entender como pode participar do desenvolvimento do projeto.

## Tipos de Contribuições

Existem várias maneiras de contribuir com o Streamly:

1. **Reportar bugs**: Se encontrar algum problema, abra uma issue descrevendo o bug
2. **Sugerir melhorias**: Ideias para novas funcionalidades são sempre bem-vindas
3. **Melhorar a documentação**: Ajude a tornar a documentação mais clara e completa
4. **Contribuir com código**: Implemente novas funcionalidades ou corrija bugs existentes

## Processo de Contribuição

### 1. Fork do Repositório

Comece fazendo um fork do repositório para sua conta GitHub:

1. Acesse a [página do repositório](https://github.com/seu-usuario/Streamly)
2. Clique no botão "Fork" no canto superior direito
3. Selecione sua conta como destino do fork

### 2. Clone o Repositório

```bash
git clone https://github.com/seu-usuario/Streamly.git
cd Streamly
```

### 3. Crie uma Branch

Crie uma branch para trabalhar nas suas alterações:

```bash
git checkout -b nome-da-sua-branch
```

Use um nome descritivo para sua branch, como `adicionar-funcionalidade-x` ou `corrigir-bug-y`.

### 4. Faça suas Alterações

Implemente suas alterações no código. Algumas sugestões de melhorias para o Streamly:

- Adicionar sistema de usuários com login e senha
- Implementar persistência de dados em arquivo ou banco de dados
- Adicionar categorias para os filmes
- Implementar um sistema de avaliação de filmes
- Criar uma interface gráfica (GUI) para o sistema

### 5. Teste suas Alterações

Certifique-se de que suas alterações funcionam corretamente e não quebram funcionalidades existentes.

### 6. Commit e Push

Commit suas alterações e envie para seu repositório:

```bash
git add .
git commit -m "Descrição clara das alterações"
git push origin nome-da-sua-branch
```

### 7. Crie um Pull Request

1. Acesse seu fork no GitHub
2. Clique em "Compare & pull request"
3. Preencha o título e a descrição do pull request
4. Clique em "Create pull request"

## Diretrizes de Código

Para manter a qualidade do código, siga estas diretrizes:

- Mantenha o código simples e legível
- Adicione comentários explicando partes complexas
- Siga as convenções de nomenclatura do Python (snake_case para variáveis e funções)
- Trate exceções adequadamente
- Evite código duplicado

## Sugestões de Melhorias

Aqui estão algumas ideias para melhorar o Streamly:

### Melhorias Básicas

- Corrigir o nome do arquivo no README (de `locadora.py` para `streamly.py`)
- Adicionar mais filmes ao catálogo inicial
- Melhorar as mensagens de erro e feedback ao usuário

### Novas Funcionalidades

- **Sistema de Usuários**: Permitir cadastro e login de múltiplos usuários
- **Persistência de Dados**: Salvar o estado do sistema em arquivo JSON ou banco de dados
- **Categorias de Filmes**: Adicionar gêneros e permitir filtrar por categoria
- **Sistema de Busca**: Permitir buscar filmes por nome ou categoria
- **Histórico de Aluguéis**: Manter um histórico de filmes alugados por usuário

### Refatoração

- Reorganizar o código usando funções (def) para melhor modularidade
- Implementar classes para representar filmes, usuários e o sistema
- Separar a interface do usuário da lógica de negócio

## Dúvidas?

Se tiver dúvidas sobre como contribuir, abra uma issue no repositório ou entre em contato com os mantenedores do projeto.