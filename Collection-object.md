## změna číslování Cataloge Number
- lze dělat i průběžně, jenom potom nejdou přeuložit staré CO dokud se jejich CatNr nedoupraví aby fitovalo masce
- autoinkrement nemá sekvenci, prostě koukne a najde si nejvyšší hodnotu a za ní vždy začíná - je tedy možné "nechat si gap" pro staré záznamy tím že vložím ručně jeden s vyšším číslem..

1) App resource -> Field formatters ->Collectin object si vytvořím novou masku, prý je nutné to udělat na úrovni Discipline i Collection (specifické pro Catalogue Number)
2) System config - u daných Collection uvedu nový typ