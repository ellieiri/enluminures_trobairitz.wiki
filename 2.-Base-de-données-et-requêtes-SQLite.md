## Base de données SQLite

La base de données qui a constitué le coeur de mon travail peut être téléchargée [ici](https://github.com/ellieiri/enluminures_trobairitz/blob/main/enluminurestrobairitz.db).

## Requêtes SQLite

<html xmlns="http://www.w3.org/1999/xhtml">

## Compter les positions de corps par genre

<body>
    <p>
        
    SELECT bp.pk_body_position, ch.gender, count(*) as effectif
    FROM character ch, 
    WHERE ch.fk_body_position = bp.pk_body_position
    GROUP BY bp.pk_body_position, ch.gender;
</p>


Résultat : [requete_6_corps.csv](https://github.com/ellieiri/enluminures_trobairitz/files/12385814/requete_6_corps.csv)



</body>
</html>

<html xmlns="http://www.w3.org/1999/xhtml">

## Compter les types de vêtements par genre

<body>
    <p>
        
    SSELECT cl.definition, ch.gender
    FROM person p,character ch, clothing cl
    WHERE ch.fk_person = pk_person 
    AND ch.fk_clothing = pk_clothing
    GROUP BY cl.definition, ch.gender;
</p>


Résultat : [requete_3_habits.csv](https://github.com/ellieiri/enluminures_trobairitz/files/12385833/requete_3_habits.csv)




</body>
</html>

<html xmlns="http://www.w3.org/1999/xhtml">

## Compter les positions des mains par genre

<body>
    <p>
        
    SELECT hp.pk_hand_position, ch.gender, count(*) as effectif
    FROM character ch, hand_position hp
    WHERE ch.fk_hand_position = hp.pk_hand_position
    GROUP BY hp.pk_hand_position, ch.gender;
</p>


Résultat : [requete_5_mains.csv](https://github.com/ellieiri/enluminures_trobairitz/files/12385841/requete_5_mains.csv)




</body>
</html>


<html xmlns="http://www.w3.org/1999/xhtml">

## Compter les arrière-plans par genre

<body>
    <p>
        
    SELECT b.pk_background, ch.gender, count(*) as effectif
    FROM character ch, background b
    WHERE ch.fk_background = b.pk_background
    GROUP BY b.pk_background, ch.gender;
</p>


Résultat : [requete_2_arriere_plan.csv](https://github.com/ellieiri/enluminures_trobairitz/files/12385847/requete_2_arriere_plan.csv)




</body>
</html>

<html xmlns="http://www.w3.org/1999/xhtml">

## Compter occurences de poète.sse.s

<body>
    <p>
        
    SELECT p.label, count(*) as effectif
    FROM character ch, person p
    WHERE ch.fk_person = p.pk_person
    GROUP BY p.pk_person;
</p>


Résultat : [requete_1_occurrences.csv](https://github.com/ellieiri/enluminures_trobairitz/files/12385851/requete_1_occurrences.csv)





</body>
</html>

<html xmlns="http://www.w3.org/1999/xhtml">

## Compter les objets par genre

<body>
    <p>
        
    SELECT o.pk_object, ch.gender, count(*) as effectif
    FROM character ch, object o
    WHERE ch.fk_object = o.pk_object
    GROUP BY o.pk_object, ch.gender
</p>


Résultat : [requete_4_objets.csv](https://github.com/ellieiri/enluminures_trobairitz/files/12385853/requete_4_objets.csv)






</body>
</html>