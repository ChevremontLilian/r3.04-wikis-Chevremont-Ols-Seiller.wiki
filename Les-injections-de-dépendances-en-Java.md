# Les injections de dépendances

## Définition
Les injections de dépendances sont des [patrons de conception](https://fr.wikipedia.org/wiki/Patron_de_conception) qui  permettent à un objet de recevoir dynamiquement la [dépendance](https://fr.wikipedia.org/wiki/Injection_de_d%C3%A9pendances) adapté à ses besoins sans avoir à la créer de façon statique.

Une dépendance est un objet externe qui est nécessaire au bon fonctionnement d'un objet. Cet objet peut être soit :
* Une classe abstraite
* Une interface

Il faut voir la dépendance comme étant un outils qui ne possède que des méthodes.

## Fonctionnement
Une injection de dépendance se fait généralement avec un [Framework](https://fr.wikipedia.org/wiki/Framework), et dans la plus part des cas, le Framework utilisé est Spring. Les Framework sont très utilisés car ils sont beaucoup plus simple et optimisé.

Lorsqu'une classe nécessite une dépendance, la passer directement en paramètre n'est pas forcément la solution la plus adaptée; c'est ici que la le principe d'injection prend son sens, le Framework va permettre de référencer les dépendances et va permettre aux objets qui en ont besoin d'y accéder de façon dynamique.

### Exemple
Prenons une classe *"gestionnaireCommande"* qui permet de valider les achats sur un site de vente en ligne. Au lieu que la classe crée elle même un outil pour envoyer des mails de confirmation, elle fait appel à un Framework qui va injecter un service de notification via son constructeur.

Le comportement du Framework va s'apparenter à celui d'une personne qui recherche un outil dans un magazine, lorsqu'un objet a besoin d'une dépendance, le Framework cherche l'outil demandé et créer une référence précise, elle peut être temporaire (juste le temps de l'exécution d'une fonction) ou elle peut durée le temps de vis de la classe qui l'utilise.

Reprenons le cas du gestionnaire de commande, l'injection de dépendance, va nous permettre de pouvoir changer à tout moment d'outil (exemple : passer d'un service d'envoie par email à un service d'envoie par SMS)

## Programmation
Etape 1 : Déclarer les implémentations comme un objet Java géré par Spring
```java
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Service;

@Component
public class ServiceEmail implements ServiceNotification {
    @Override
    public void envoyer(String destinataire) {
        System.out.println("Email envoyé");
    }
}
```

Etape 2 : Injecter la dépendance dans GestionnaireCommande
Spring détecte le constructeur et injecte ServiceNotification.
```java
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Component
public class GestionnaireCommande {
    private final ServiceNotification serviceNotification;

    public GestionnaireCommande(ServiceNotification serviceNotification) {
        this.serviceNotification = serviceNotification;
    }

    public void validerCommande(String client) {
        serviceNotification.envoyer(client);
    }
}
```

Etape 3 : Démarrer Spring
Au démarrage, Spring assemble les dépendances et exécute les méthodes.
```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ApplicationContext;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(Application.class, args);
	GestionnaireCommande gestionnaire = context.getBean(GestionnaireCommande.class);
        gestionnaire.validerCommande("client@email.com");
    }
}
```

