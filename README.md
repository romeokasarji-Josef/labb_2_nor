Laboration 2 – Företagets personalregister

Syfte

Syftet med laborationen är att skapa en databas för ett företags personalregister och representera samma struktur med Java-klasser.

Entiteter

Jag har identifierat tre entiteter: Department, Employee och AccessCard.

Attribut

Department innehåller department_id, name och office_location.

Employee innehåller employee_id, first_name, last_name, email, employment_date och department_id.

AccessCard innehåller card_id, card_number, issue_date, expiration_date och employee_id.

Relationer

En avdelning kan ha flera anställda eller sakna anställda. Varje anställd måste tillhöra exakt en avdelning.

En anställd kan ha högst ett passerkort. Ett passerkort tillhör exakt en anställd.

Databastabeller och regler

Databasen innehåller tre tabeller: Department, Employee och AccessCard.

Primärnycklar används för att identifiera varje post. Främmande nycklar används för att koppla samman tabellerna.

E-postadressen i Employee är unik. Kortnumret i AccessCard är också unikt.

SQL-frågor

G1 – Anställda med avdelning

Jag använder INNER JOIN för att visa anställdas förnamn, efternamn och avdelning.

G2 – Avdelningar med anställda

Jag använder LEFT JOIN för att visa alla avdelningar, även de som saknar anställda.

Testdata

Jag har lagt in tre avdelningar: IT, HR och Finance. Jag har även lagt in fyra anställda och två passerkort.

Testdatan visar att flera anställda kan tillhöra samma avdelning, att en avdelning kan sakna anställda och att anställda kan sakna passerkort.

Java-applikationen

Jag har skapat fyra Java-klasser: Employee, Department, AccessCard och Main.

Employee innehåller uppgifter om anställda och kopplingar till Department och AccessCard.

Department innehåller avdelningens namn och kontorsort.

AccessCard innehåller kortnummer, utfärdandedatum och sista giltighetsdatum.

Main skapar objekt med testdata och skriver ut informationen i konsolen.

Java-klasserna motsvarar tabellerna i databasen. Relationerna representeras genom objektattribut. En anställd har ett Department-objekt och kan ha ett AccessCard-objekt. Om den anställde saknar passerkort används null.

Java-applikationen använder fiktiv testdata och behöver ingen direkt databasanslutning enligt laborationens instruktioner.

Slutsats

Laborationen har resulterat i en databas med tre tabeller och en Java-applikation som representerar samma struktur. Jag har även använt INNER JOIN och LEFT JOIN för att hämta information från flera tabeller.
![img.png](img.png)