Nume proiect: Expense / Budget Tracker in Vanilla JavaScript

Nume student: Petre Maria
Tema: T4 Testare unitara in Javascript 

Aplicatie web pentru administrarea unui buget lunar, a veniturilor si cheltuielilor. Proiectul este facut in Vanila Javascript, pentru teste am folosit Jest si Stryker

## Functionalitati implementate

- validarea bugetului
- validarea tranzactiilor
- calcularea veniturilor si cheltuielilor
- calcularea soldului
- calcularea bugetului ramas
- filtrarea tranzactiilor
- formatarea valorilor monetare

## Strategii de testare utilizate
Black-box Testing realizat pe baza specificatiilor, nu a codului.

### Equivalence Partitioning
Au fost create clase de echivalenta valide si invalide pentru:
- buget
- descriere tranzactie
- suma
- categorie
- tip tranzactie
- data

### Boundary Value Analysis
Au fost testate valori de frontiera:
- 0
- 0.01
- 1.000.000
- 1.000.000.01
- descrieri de 2, 3, 60 și 61 caractere

### Functional Testing
Au fost testate functionalitatile principale:
- calcul totaluri
- filtrare tranzactii
- formatare sume
- validare tranzactii

### Input Validation Testing
Au fost validate:
- campuri goale
- valori negative
- tipuri invalide
- categorii invalide
- date invalide

White-box Testing a fost realizat utilizand rapoartele de coverage generate de Jest.

Au fost analizate:
- Statement Coverage
- Branch Coverage
- Function Coverage
- Line Coverage

## Rularea aplicatiei
Instalare dependinte:
npm install

Pornirea aplicatiei:
npm start

Rulare teste:
npm test

Coverage:
npm run test:coverage

Mutation Testing:
npm run nutation

## Analiza claselor de echivalenta
Aplicatie primeste: budget (introdus de utilizator), description (descrierea tranzactiei), amount (suma tranzactiei), type (tipul tranzactiei-cheltuiala/venit), category (categoria tranzactiei), date (data tranzactiei).
### Pentru buget

B1 = {budget | 0 <= budget <= 1.000.000} - valid

B2 = {budget | budget < 0 } - invalid

B3 = {budget | budget > 1.000.000} - invalid

B4 = {budget | budget este gol sau NaN} - invalid


### Date de test pentru buget:

b_1(0)

b_2(-1)

b_3(1000000.01)

b_4("")


### Pentru proprietati din tranzactie

D1 = {description | 3 <= lungimea pentru description <= 60} - valid

D2 = {description | lungimea pentru description < 3} - invalid

D3 = {description | lungimea pentru description > 60} - invalid


A1 = {amount | 0 < amount <= 1.000.000} - valid

A2 = {amount |  amount <= 0} - invalid

A3 = {amount |  amount > 1.000.000} - invalid

A4 = {amount |  amount este gol sau NaN} - invalid


T1 = {type | type ∈ multimii {income, expense}} - valid

T2 = {type | type ∉ multimii {income, expense}} - invalid


C1 = {category | category ∈ multimii {salary, food, rent, transport, health, other}} - valid

C1 = {category | category ∉  multimii {salary, food, rent, transport, health, other}} - invalid


DATE1 = {date | date este valid si date <= data de azi} - valid

DATE2 = {date | date este goala sau invalida} - invalid

DATE3 = {date | date > data de azi} - invalid


### Date de test pentru proprietatile din tranzactie:

d_1("Chirie")

d_2("ab")

d_3("aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa")


a_1(1500)

a_2(0)

a_3(1000000.01)

a_4("")


t_1("income")

t_2("gift")


c_1("salary")

c_2("car")


date_1("2026-05-03")

date_2("")

date_3("2077-05-03")


## Clase globale:
### Tranzactie

E1 = {transaction | description ∈ D1, amount ∈ A1, type ∈ T1, category ∈ C1, date ∈ DATE1} - valid

E2 = {transaction | description ∈ D2} - descrierea prea scurta

E3 = {transaction | description ∈ D3} - descrierea prea lunga

E4 = {transaction | amount ∈ A2} - suma 0 sau negativa

E5 = {transaction | amount ∈ A3} - suma prea mare

E6 = {transaction | amount ∈ A4} - suma goala sau nenumerica

E7 = {transaction | type ∈ T2} - tip invalid

E8 = {transaction | category ∈ C2} - categorie invalida

E9 = {transaction | date ∈ DATE2} - data invalida

E10 = {transaction | date ∈ DATE3} - data din viitor



### Date de test pentru clasele globale:

t_1("Chirie", 1500, "expense", "rent", "2026-05-03")

t_2("ab", 1500, "expense", "rent", "2026-05-03")

t_3("ab", -20, "expense", "rent", "2026-05-03")

t_4("Chirie", 1500, "gift", "rent", "2026-05-03")

t_5("Chirie", 1500, "expense", "car", "2026-05-03")

t_6("Chirie", 1500, "expense", "car", "2077-05-03")

t_7("Chirie", 1000000.01, "expense", "rent", "2026-05-03")

t_8("aaaaa...", 1500, "expense", "rent", "2026-05-03")


### Tabel:
| Description | Amount | Type | Category | Date | Rezultat asteptat |
|-------------|--------|------|----------|------|-------------------|
| Chirie      | 1500   | expense | rent | 2026-05-03 | Tranzactie valid |
| ab | 1500 | expense | rent | 2026-05-03 | Invalid: descriere prea scurta |
| a..a(61 chars) | 1500 | expense | rent | 2026-05-03 | Invalid: descriere prea lunga |
| Chirie | 0 | expense | rent | 2026-05-03 | Invalid: suma trebuie sa fie > 0 |
| Chirie | -20 | expense | rent | 2026-05-03 | Invalid: suma negativa |
| Chirie | 1000000.01 | expense | rent | 2026-05-03 | Invalid: suma prea mare |
| Chirie | "" | expense | rent | 2026-05-03 | Invalid: suma obligatorie |
| Chirie | 1500 | gift | rent | 2026-05-03 | Invalid: tip tranzactie invalid |
| Chirie | 1500 | expense | car | 2026-05-03 | Invalid: categorie invalida |
| Chirie | 1500 | expense | rent | "" | Invalid: data obligatorie |
| Chirie | 1500 | expense | rent | 2077-05-03 | Invalid: data in viitor |
| Salariu | 3000 | income | salary | 2077-05-03 | Tranzactie valida |

## Analiza valorilor de frontiera
Valori de frontiera:
### Budget
B1: 0

B2: -1

B3: 1000000

B4: 1000000.01

### Description
D1: "abc"

D2: "ab"

D3: "a".repeat(60)

D4: "a".reapet(61)

### Amount
A1: 0.01

A2: 0

A3: -20

A4: 1000000

A5: 1000000.01

### Date
DATE1: data de azi

DATE2: data din viitor




## Diagrame:
### Validare Buget:

<img width="810" height="726" alt="image" src="https://github.com/user-attachments/assets/b4998f44-1587-4fdc-9743-33ef89d6c7dc" />

### Validare Tranzactie:

<img width="761" height="1471" alt="Untitled Diagram" src="https://github.com/user-attachments/assets/e5e1722a-6567-45d4-ac7e-468595fb1b39" />


## Teste rulate inital:

<img width="631" height="769" alt="image" src="https://github.com/user-attachments/assets/1761dbc9-6b89-49b8-9a64-80d6c0563672" />

### Coverage:

<img width="684" height="890" alt="image" src="https://github.com/user-attachments/assets/097eb30e-9765-404a-bc1a-95b622b6b5b4" />

<img width="901" height="195" alt="image" src="https://github.com/user-attachments/assets/3e4206ae-fd3a-4bc2-9d50-8ce836c3d8a0" />


### Mutation:

<img width="1623" height="510" alt="image" src="https://github.com/user-attachments/assets/2fbb4ff5-98b0-4a87-96fb-aa4d7eb81fbd" />


## Teste rulate dupa acoperirea cazurilor gasite de generatorul de mutanti:

### Coverage:

<img width="731" height="315" alt="image" src="https://github.com/user-attachments/assets/4cbe6d9b-04a1-49b5-aa53-320698783eb6" />


<img width="1915" height="254" alt="image" src="https://github.com/user-attachments/assets/19a4ccad-94d2-47e6-ae66-cc7f8e0f0958" />


### Mutation:

<img width="1716" height="454" alt="image" src="https://github.com/user-attachments/assets/27898742-de9f-4712-b995-d861b01b7b19" />


