## Base de données SQLite

La base de données qui a constitué le coeur de mon travail peut être téléchargé [ici](https://github.com/ellieiri/enluminures_trobairitz/blob/main/enluminurestrobairitz.db).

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

## Quels textes sont-ils illustrés par une enluminure légendée contenant "Guenièvre", et dans quels manuscrits ?

<body>
    <p>
        
    SELECT m.legend, m.fk_text_section, ms.pk_manuscript
    FROM miniature m, miniature_is_in_manuscript mm, manuscript ms
    WHERE m.legend LIKE '%Guenièvre%' 
    AND mm.fk_manuscript = ms.pk_manuscript
    AND mm.fk_miniature = m.pk_miniature
</p>


Résultat : [requête 4.csv](https://github.com/ellieiri/enluminures_arthuriennes/files/10474335/requete.4.csv)



</body>
</html>