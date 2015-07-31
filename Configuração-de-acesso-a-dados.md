## Introdução

Utilizando o ZendAccessManager é possível, dentro de uma estrutura pré-definida, construir estratégias de acesso a dados para serem utilizadas de uma maneira simples. Supondo que exista uma tabela **cad_contrato**, e diferentes usuários com diferentes níveis de acesso num sistema precisam acessar os dados dessa tabela, de formas diferentes, de modo que cada nível de acesso poderá ver apenas dados específicos, como proceder?

```php
// Obtém o usuário armazenado na sessão
$usuario = (new UserContainer())->getCurrentUser();

// Obtém a estratégia de acesso definida para o usuário
$estrategia = ContratoStrategyManager::getStrategyFor($usuario);

// Acessa os dados de acordo com a estratégia
$contratos = $estrategia->fetchContratos();

```

## Criando uma estrutura