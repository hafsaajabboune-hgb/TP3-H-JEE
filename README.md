## TP - Spring : Stratégies d'injection sans modification métier

Objectif
Respecter le principe OCP en changeant d'implémentation IDao sans toucher à MetierImpl ni à la classe d'exécution.

Stratégies implémentées

-   Profils Spring (dev, prod, file, api)

-   Priorité avec @Primary

-   Alias via @Bean dans une classe de configuration

 -  Sélection par propriétés externes (@PropertySource + @Value)
# test dev
<img width="775" height="298" alt="test 1-dev" src="https://github.com/user-attachments/assets/5b132d04-2d14-4ff3-a0a5-ab071bb450f6" />
# test prod
<img width="812" height="370" alt="test 2-prod" src="https://github.com/user-attachments/assets/0db476b8-65fa-4cd4-9ec2-d4cf93d9ee8a" />
# test file
<img width="739" height="345" alt="test3-file" src="https://github.com/user-attachments/assets/7a42ca44-73d2-4426-b2ca-76d3752e2484" />
# test api
<img width="733" height="309" alt="test4-api" src="https://github.com/user-attachments/assets/efcdf8ed-c438-44b3-964e-a1bea34cf913" />

<img width="310" height="497" alt="stric" src="https://github.com/user-attachments/assets/bfe9ba1b-155b-4295-b129-ed3c325b554d" />
