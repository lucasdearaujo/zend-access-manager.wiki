## Introdução

Utilizando o ZendAccessManager é possível, dentro de uma estrutura pré-definida, construir estratégias de acesso a dados para serem utilizadas de uma maneira simples. Supondo que exista uma tabela **cad_contrato**, e diferentes usuários com diferentes níveis de acesso num sistema precisam acessar os dados dessa tabela, de formas diferentes, de modo que cada nível de acesso poderá ver apenas dados específicos, como proceder?

```php
try
{
   // Obtém o usuário armazenado na sessão
   $usuario = (new UserContainer())->getCurrentUser();

   // Obtém a estratégia de acesso definida para o usuário
   $sm = new ContratoStrategyManager();
   $estrategia = $sm->getStrategyFor($usuario);

   // Acessa os dados de acordo com a estratégia
   $contratos = $estrategia->fetchContratos();

   // [...]
   // Exibe contratos...
}
catch(StrategyNotFoundException $e)
{
   // Acesso negado...
}
```

## Entendendo a estrutura

Para criar uma estrutura de acesso a dados personalizada devemos ter em mente que precisaremos de três coisas: um *TableGateway*, responsável por executar as operações nos banco de dados, ao menos uma *Strategy* de acesso aos dados, e um *StrategyManager*, responsável por fazer a escolha da estratégia de acordo com as regras definidas no mesmo.

### StrategyManager
![](http://i.imgur.com/k6dDoPR.png)

## Criando uma estratégia de acesso a dados

### Criando um TableGateway

Por definição, toda estratégia de acesso a dados, precisa estar ligada a um tablegateway. Portanto, se vai fazer uma estratégia de acesso a dados, o primeiro a se fazer, é criar a classe que acessa os dados, para em seguida, executá-la na estratégia.

```php
class ContractTable extends AbstractTableGateway
{
   public function __construct()
   {
      $this->table = "cad_contrato";
      $this->adapter = GlobalAdapterFeature::getStaticAdapter();
   }
}
```

### Criando uma interface de acesso a dados

```php
interface ContractStrategyInterface extends DataAccessStrategyInterface
{
   public function fetchRecentContracts();
   public function fetchAllContracts();
} 
```