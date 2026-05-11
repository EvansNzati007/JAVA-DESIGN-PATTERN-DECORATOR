 🍕 Design Pattern Decorator — Gestion de Pizzeria

Implémentation du **Design Pattern Decorator** en Java, appliqué à un système de commande de pizzas.  
L'objectif : ajouter des options à une pizza **dynamiquement**, sans modifier les classes existantes.

---

##  Concept du Pattern Decorator

Le pattern Decorator permet d'ajouter des comportements à un objet **à l'exécution**, en l'enveloppant dans des classes décorateurs. C'est une alternative flexible à l'héritage.
PizzaCommande (interface)
└── PizzaBase (composant de base)
└── OptionPizza (décorateur abstrait)
├── FromageSupp
├── GarnitureSpeciale
├── EmballageEco
├── SaucePremium
└── LivraisonExpress

---

## 📁 Structure du projet
src/
├── PizzaCommande.java       # Interface de base
├── PizzaBase.java           # Pizza simple sans options
├── OptionPizza.java         # Décorateur abstrait
├── FromageSupp.java         # Option : fromage supplémentaire
├── GarnitureSpeciale.java   # Option : garniture spéciale
├── EmballageEco.java        # Option : emballage écologique
├── SaucePremium.java        # Option : sauce premium
├── LivraisonExpress.java    # Option : livraison express
└── Main.java                # Point d'entrée — démonstration

---

## ▶️ Exemple d'utilisation

```java
// Pizza de base
PizzaCommande pizza = new PizzaBase("poulet");

// Ajout dynamique d'options
pizza = new FromageSupp(pizza);
pizza = new SaucePremium(pizza);
pizza = new LivraisonExpress(pizza);

System.out.println(pizza.getDescription());
// → Pizza poulet + Fromage supplémentaire + Sauce premium + Livraison express
```

---

## 🚀 Lancer le projet

**Prérequis :** Java 8+

```bash
# Compiler
javac src/*.java -d out/

# Exécuter
java -cp out Main
```

---

## 💡 Cas d'usage réels

Le pattern Decorator est utilisé dans :
- `java.io` — `BufferedReader`, `InputStreamReader` wrappent des streams
- Les middlewares NestJS / Express
- Les systèmes de logging avec plusieurs niveaux

---

## 👨🏾‍💻 Auteur

**Evans Nzati** — [linkedin.com/in/evansnzati](https://linkedin.com/in/evansnzati)  
Étudiant en Master 2 Génie Logiciel · ESGIS Gabon- Sofware Engineering Student