## StrategyManager

O StrategyManager, dentro do sistema, será a engrenagem responsável pela leitura do contexto, e definição da estratégia para a qual o resultado será direcionado, funcionando como um [mediador](https://sourcemaking.com/design_patterns/mediator), entre a requisição, e a resposta. Para criar um mediador, basta estender a classe _AbstractStrategyManager_, adicionar suas estratégias, escrever a rotina de leitura e retorno das estratégias, como no exemplo a seguir.


### Implementação
```php
class PackageStrategyManager extends AbstractStrategyManager
{
   public function configure()
   {
      $this->addStrategy('Default', new DefaultPackageStrategy());
      $this->addStrategy('Sedex',   new SedexPackageStrategy());
      $this->addStrategy('Sedex10', new Sedex10PackageStrategy());
      $this->addStrategy('PAC',     new PacPackageStrategy());
   }

   public function getStrategyForContext($context)
   {
       $strategyName = $this->matchBetterStrategyForContext($context);
       return $this->getStrategy($strategyName);
   }
}
```

### Utilização

```php
$cep = '87710-130';
$psm = new PackageStrategyManager();
return $psm->getStrategyForContext($cep);

```