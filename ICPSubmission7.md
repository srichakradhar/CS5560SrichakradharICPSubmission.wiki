1. Create your own ontology using Protégé tool and:

a. Report the entities
* Margherita
* Hot_and_spicy
* Seafood
* Vegetarian
* Cheesey
* Tomato_topping
* Mozarella_topping
* Spicy_beef_toping
* Pepperoni_topping
* Thick_crust
* Thin_crust

b. Report the predicates
* has_topping (Pizza, Pizza_topping)
* has_base (Pizza, Pizza_base)
* has_spiciness (Pizza_topping, Value)

c. Report the triplets
* Margherita_pizza -> has_topping -> Tomato_topping
* Seafood_pizza -> has_base -> Thin_crust
* Mozarella_topping-> has_spiciness -> Hot_value
* Hot_and_spicy_pizza -> has_spiciness -> Hot_value
* Cheesey_pizza -> has_base -> Thick_crust

2. Display your ontology using VOWL (http://www.visualdataweb.de/webvowl/)

# Pizza Ontology
![Pizza Ontology](https://user-images.githubusercontent.com/1732922/77036770-40af8400-6986-11ea-9310-59586fc0a97c.png)

### Visualization on [visualdataweb](http://www.visualdataweb.de/webvowl/#file=pizzas.owl)

# Class Hierarchy
![Class Hierarchy](https://user-images.githubusercontent.com/1732922/77037175-b283cf80-697e-11ea-8cdb-de0da9c2e80e.png)

## Main categories
* Pizza
* Pizza_base
* Pizza_topping

## Sub Categories
* Pizza_base ← Thick_crust, Thin_crust,…
* Pizza_topping ← Tomato_topping, Mozarella_topping, Spicy_beef_toping, Pepperoni_topping, …
* Pizzas (primitive) ← Margherita, Hot_and_spicy, Seafood, …
* Pizzas (define) Vegetarian*, Cheesey*

![Object Properties](https://user-images.githubusercontent.com/1732922/77037430-540b2100-697f-11ea-817b-db39383ba339.png)

## Object properties - their domain and ranges
* has_topping (Pizza, Pizza_topping)
* has_base (Pizza, Pizza_base)
* has_spiciness (Pizza_topping, Value)

![Data Properties](https://user-images.githubusercontent.com/1732922/77037687-dd225800-697f-11ea-8a69-1ec213816ce4.png)

## Data properties
* Name
* Size
* Price

![Individuals](https://user-images.githubusercontent.com/1732922/77037804-27a3d480-6980-11ea-9cfe-2f2feeadf8e9.png)

## Individuals
* six_inch
* 12_inch

## SPARQL Query
![SPARQL Query](https://user-images.githubusercontent.com/1732922/77037869-53bf5580-6980-11ea-9721-b5cdfe1d18c3.png)
