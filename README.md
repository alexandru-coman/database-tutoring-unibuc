# 🏛️ Tutoriat Baze de Date – FMI Unibuc

![Oracle SQL](https://img.shields.io/badge/Oracle-SQL-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Database Management](https://img.shields.io/badge/Database-Management-005571?style=for-the-badge&logo=databricks&logoColor=white)
![Education](https://img.shields.io/badge/Education-FMI_Unibuc-4CAF50?style=for-the-badge&logo=google-scholar&logoColor=white)

Acesta este depozitul oficial al **Tutoriatului de Baze de Date**, organizat în cadrul **Facultății de Matematică și Informatică, Universitatea din București (FMI Unibuc)**. Documentul de față descrie exhaustiv subiectele abordate pe parcursul sesiunilor de tutoriat dedicate studiului bazelor de date relaționale prin intermediul limbajului SQL și al platformei Oracle Database.

Obiectivul principal al acestui program educațional este de a facilita asimilarea conceptelor fundamentale și de a oferi un cadru teoretic riguros pentru operarea sistemelor Oracle Database, concentrându-se preponderent pe instrucțiunile SQL de definire și manipulare a datelor.

> **Noutăți:** Materialele didactice privind crearea și gestionarea vizualizărilor (Views), precum și exemplificarea operației de DIVIZIUNE (Relational Division), au fost adăugate în depozit.
> *Lectură suplimentară (Diviziune Relațională):* [The Relational Division (Universitatea din Elveția Italiană)](https://www.inf.usi.ch/faculty/soule/teaching/2016-fall/db/division.pdf)

---

## 📑 Programa Analitică a Tutoriatului

Materialul este structurat într-o manieră secvențială, avansând de la noțiunile introductive spre concepte de o complexitate superioară:

### 1. Instalarea și Configurarea Mediului de Dezvoltare
- **Desfășurarea Infrastructurii:** Ghid pas cu pas pentru instalarea Oracle Database 19c (consultați documentul `Instalare_Oracle19c_Windows.pdf`). 
  - [Descărcare Kit Instalare Oracle 19c](https://www.oracle.com/database/technologies/oracle19c-windows-downloads.html)
- **Configurarea Instrumentelor Client:** Instalarea și configurarea utilitarului de interogare Oracle SQL Developer.
  - [Descărcare Oracle SQL Developer](https://www.oracle.com/database/sqldeveloper/technologies/download/)

### 2. Limbajul de Definire a Datelor (DDL - Data Definition Language)
- **Proiectarea Schemelor Relaționale:** Utilizarea instrucțiunilor `CREATE TABLE`, definirea constrângerilor de integritate și selectarea tipurilor de date adecvate (ex. `NUMBER`, `VARCHAR2`, `DATE`).
- **Alterarea Structurii:** Modificarea tabelelor folosind instrucțiunea `ALTER TABLE` pentru adăugarea, modificarea sau eliminarea coloanelor și a cheilor (primare și străine).

### 3. Limbajul de Manipulare a Datelor (DML - Data Manipulation Language)
- **Gestiunea Înregistrărilor:** Implementarea instrucțiunilor fundamentale `INSERT`, `UPDATE` și `DELETE`.
- **Subinterogări (Subqueries):** Formularea interogărilor complexe și înlănțuite pentru extragerea datelor corelate din structuri relaționale multiple.

### 4. Funcții de Agregare și Gruparea Datelor
- **Funcții de Agregare (Grup):** Aplicarea funcțiilor matematice și statistice asupra seturilor de date (`COUNT`, `AVG`, `SUM`, `MAX`, `MIN`).
- **Tehnici de Grupare:** Utilizarea clauzelor `GROUP BY` pentru condensarea înregistrărilor și `HAVING` pentru filtrarea grupurilor rezultate pe baza condițiilor de agregare.

### 5. Manipularea Șirurilor de Caractere (Pattern Matching)
- **Căutarea pe Bază de Tipare:** Operarea cu instrucțiunea `LIKE` și caracterele de înlocuire (*wildcards* - `%` și `_`) în scopul validării și filtrării seturilor de text.

### 6. Operații de Compunere (Joins) și Vizualizări (Views)
- **Îmbinarea Relațiilor (Joins):** Studiul aprofundat al produselor carteziene filtrate și al legăturilor între tabele: `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` și `FULL OUTER JOIN`.
- **Abstractizarea Datelor (Views):** Construirea și implementarea vizualizărilor pentru ascunderea complexității interogărilor de bază și garantarea unui nivel adițional de securitate și reutilizare a logicii SQL.

---

## 🎯 Obiectivele Educaționale

Prezentul program de tutoriat este proiectat pentru a furniza participanților o fundație solidă și riguroasă în domeniul proiectării și administrării bazelor de date Oracle. Prin parcurgerea modulelor propuse, cursanții vor dezvolta competențe esențiale în definirea structurilor de date complexe, în formularea interogărilor avansate și în prelucrarea optimă a informațiilor din baze de date relaționale.

---

## 📚 Resurse Bibliografice și Materiale Suplimentare

Pentru o aprofundare temeinică a subiectelor, recomandăm consultarea următoarelor resurse academice și oficiale:
- **Documentația Oficială Oracle:** [Oracle Database Documentation](https://docs.oracle.com/en/database/)
- **Bibliografie Universitară (FMI Unibuc):**
  - [Proiectarea Bazelor de Date](https://drive.google.com/drive/folders/1rrW0tv5HsUQ1f_8yTrQJqiPv98AdxgcB)
  - [Limbaje Neprocedurale - Oracle 10g](https://drive.google.com/drive/folders/1V4mfq_aiKH10qWHCkALY0aVCQBP6NExv?usp=sharing)
- **Forumuri și Comunități Profesionale:** Stack Overflow, Oracle Community.

---

## 🤝 Contribuții și Feedback

Acest depozit reprezintă un efort colaborativ și iterativ. Orice propuneri de îmbunătățire, clarificare sau extindere a materialelor didactice sunt încurajate. Studenții și colaboratorii sunt invitați să transmită observațiile lor echipei de organizare a tutoriatului sau să inițieze cereri de modificare (*Pull Requests*) direct pe acest depozit.
