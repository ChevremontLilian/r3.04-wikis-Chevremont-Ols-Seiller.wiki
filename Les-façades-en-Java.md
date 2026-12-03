## Definition d'une façade en Java
Une **[façade](https://fr.wikipedia.org/wiki/Fa%C3%A7ade_(patron_de_conception))** en Java est par définition "un **patron de conception structurel** qui fournit une **interface simplifiée** à un **sous système complexe**" . Une façade peut servir ainsi à cacher la **complexité** d'un système pour en simplifier l'usage, à **protéger le sous système**, et doit **utiliser les différentes classes du sous système** dans le bon ordre. La personne utilisant l'interface **ne doit pas gérer les détails internes**, et **n'est pas un composant du sous système**. En clair, une façade **ne remplace pas un sous système** mais vise à **orchestrer son execution**.
Conséquemment, une facade en elle même **ne doit normalement pas porter de logique métier** : elle centralise les appels des différentes classes du sous système, **combine** et **execute** ce qu'il faut et quand il le faut.

## Exemple

Si l'on prend un exemple simple, une façade est comparable à une borne de commande dans un fast-food : elle simplifie le fait de passer une commande, mais **ce n'est pas la borne qui cuisine la commande**. Le client utilise la façade (ici la borne) au lieu d'aller en cuisine demander à chaque employé les différentes parties de sa commande (burger, frites, glaces..). 
Grâce à la façade (toujours la borne) le client **ne va pas en cuisine** (et ne doit d'ailleurs pas y entrer) pour commander et commande ce qu'il veut si il le peut. De plus, la borne lui propose des toppings pour glace que si il commande une glace (elle fait **la bonne chose au bon moment**).

## Resumé

Une façade en java doit : 
* simplifier un système 
* protéger le sous système 
* utiliser les classes du sous système (au bon moment) et les centraliser

elle ne doit pas : 
* remplacer un sous système
* porter un logique métier lourde (elle doit principalement en utiliser et non en implémenter)

En java, une implémentation de façade concrète ressemble à ça : 

```Java
// Sous-systèmes
class UnSteak {
    public void cuire() {...}
}
class UnOeuf {
    public void cuire() {...}
}

// Façade
class PlatFacade {
    private UnOeuf oeuf;
    private UnSteak steak;
    public PlatFaçade (String lesteak, String loeuf) {
      oeuf = new UnOeuf(loeuf);
      steak = new UnSteak(lesteak);
  }
    public void faireplat() {
      oeuf.cuire();
      steak.cuire();
  }
}
PlatFacade plat = new PlatFacade("steak","oeuf");
plat.faireplat();
```

*[Source](https://refactoring.guru/fr/design-patterns/facade/java/example)*
