Gestiunea Elevilor Bursieri la Liceu (Web Edition)
Platformă web full-stack dezvoltată pentru administrarea eficientă și monitorizarea procesului de acordare a burselor școlare (Merit, Socială, Performanță). Sistemul oferă o interfață intuitivă pentru gestionarea bazei de date a elevilor, asigurând în același timp confidențialitatea prin acces securizat pe roluri.
 Tehnologii și Librării
•	Back-end: PHP pentru logica de business și procesarea datelor.
•	Bază de Date: MySQL cu extensia PDO pentru interogări securizate și protecție împotriva SQL Injection.
•	Front-end: HTML5, CSS3 și JavaScript pentru o interfață interactivă.
•	Grafice: Chart.js pentru reprezentări statistice dinamice (Bar, Pie, Line, Polar Area).
•	Export Rapoarte: FPDF pentru documente PDF și PhpSpreadsheet pentru fișiere Excel (XLS/XLSX).
•	Server: Arhitectură testată pe mediu XAMPP (Apache + MySQL).
 Funcționalități Principale
1. Sistem de Acces pe Roluri
•	Vizitator: Acces public la lista bursierilor cu date anonimizate (fără nume/prenume) pentru protecția datelor personale.
•	Elev: Vizualizarea situației proprii (medie, tip bursă, valoare, status) prin autentificare cu ID unic.
•	Administrator: Panou de control complet pentru managementul elevilor și al burselor.
2. Module pentru Administrator
•	Gestionare Elevi (CRUD): Adăugarea, editarea și ștergerea elevilor din baza de date.
•	Import/Export Masiv: Încărcarea rapidă a datelor din fișiere Excel și exportul listelor filtrate în format PDF sau XLS.
•	Statistici și Analytics: Generarea de grafice interactive pentru analiza distribuției burselor pe clase și tipuri.
•	Istoric Acțiuni (Audit): Jurnalizarea detaliată a tuturor operațiunilor efectuate în sistem pentru trasabilitate totală.
 Securitate și Validare
•	Validare Server-side: Utilizarea funcțiilor isset(), trim() și conversii controlate (intval) în PHP.
•	Validare Client-side: Formulare HTML5 cu atribute de constrângere (required, min, max).
•	Protecția Datelor: Anonimizarea informațiilor sensibile în interfețele publice.

