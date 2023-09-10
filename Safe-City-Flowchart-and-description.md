Eisen
Na 5 incorrecte pogingen op een dag, blokkeert de kluis voor die dag.
Het bestuur mag de kluis openen, maakt niet uit welke de tijd of dag, administratieve medewerkers mogen alleen de kluis openen onder werktijd (van maandag t/m vrijdag van 9 tot 17u)
De kluis heeft de pincode 123752
Als de kluis opent bij correcte bevoegdheid op dat moment, wordt er Kluis opent gelogd.
Als een niet-bestuurslid de kluis opent, dan wordt er een sms gestuurd naar het bestuur.
Als de persoon wel bevoegd is, maar de pincode is incorrect, dan wordt er Verkeerde pincode gelogd.
Als de persoon niet bevoegd is om op dat moment de kluis te openen, dan gaat binnen werktijd het alarm af, als dat buiten werktijd gebeurt dan gaat het stille alarm af.
Als iemand de kluis probeert te openen worden vanaf nu volgende gegevens geregistreerd:

het aantal mislukte pogingen van de dag.
de ingevoerde pincode
de functie van de persoon (de persoon moet namelijk zijn badge scannen)
dag van de week (getal, maandag = 0, zondag = 6)
huidige tijd (in uren)
De eisen zijn ook verwerkt in onderstaande flowchart:

![safecity flowchart](https://github.com/latoyaln/safecity/assets/76912011/baac47c7-d82a-4acf-bd85-a38e3f980f5c)

----
De inlogpoging wordt meegegeven met commandline argumenten:

aantal mislukte inlogpogingen van de dag (getal)
pincode (getal)
functie (’bestuur’, ‘administratief medewerker’, ‘overig’)
dag van de week (getal, 0=maandag, 6=zondag)
tijd van de dag in uren (getal, 0-23)

----
Schrijf een script voor de smart-kluis:

De gegevens van de inlogpoging worden gelogd.
De flow van de flow-chart wordt gevolgd om het juiste resultaat te bepalen
