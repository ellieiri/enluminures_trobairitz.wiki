## Base de données SQLite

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

## Combien de manuscrits ont été produits au XIIIe siècle ?

<body>
    <p>
        
    SELECT COUNT (*)
    FROM manuscript m
    WHERE m.date 
    LIKE '%XIII%'
</p>


Résultat : [requête 2.csv](https://github.com/ellieiri/enluminures_arthuriennes/files/10472150/requete.2.csv)


</body>
</html>

<html xmlns="http://www.w3.org/1999/xhtml">

## Quels textes ont été écrits par Chrétien de Troyes et contiennent "Lion" dans leur titre ?

<body>
    <p>
        
    SELECT *
    FROM text_section ts
    WHERE ts.fk_person = 1 
    AND ts.title
    LIKE '%Lion%'
</p>


Résultat : [requête 3.csv](https://github.com/ellieiri/enluminures_arthuriennes/files/10472198/requete.3.csv)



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