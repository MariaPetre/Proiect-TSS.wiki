# Expense / Budget Tracker in Vanilla JavaScript

Aplicatie web pentru administrarea unui buget lunar, a veniturilor si cheltuielilor. Proiectul este facut in Vanila Javascript, pentru teste am folosit Jest si Stryker

## Functionalitati implementate

- validarea bugetului
- validarea tranzactiilor
- calcularea veniturilor si cheltuielilor
- calcularea soldului
- calcularea bugetului ramas
- filtrarea tranzactiilor
- formatarea valorilor monetare

Strategii de testare utilizate
Black-box Testing

Testele black-box au fost realizate pe baza specificațiilor aplicatiei, fara analizarea implementarii interne.

Equivalence Partitioning
Au fost create clase de echivalenta valide si invalide pentru:
- buget
- descriere tranzactie
- suma
- categorie
- tip tranzactie
- data

Boundary Value Analysis
Au fost testate valori de frontiera:
- 0
- 0.01
- 1.000.000
- 1.000.000.01
- descrieri de 2, 3, 60 și 61 caractere

Functional Testing
Au fost testate functionalitatile principale:
- calcul totaluri
- filtrare tranzactii
- formatare sume
- validare tranzactii

Input Validation Testing
Au fost validate:
- campuri goale
- valori negative
- tipuri invalide
- categorii invalide
- date invalide

White-box Testing
White-box testing a fost realizat utilizand rapoartele de coverage generate de Jest/Istanbul.

Au fost analizate:
- Statement Coverage
- Branch Coverage
- Function Coverage
- Line Coverage

Rularea aplicatiei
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


Diagrame:
Validare Buget:

<img width="810" height="726" alt="image" src="https://github.com/user-attachments/assets/b4998f44-1587-4fdc-9743-33ef89d6c7dc" />

Validare Tranzactie:

<img width="761" height="1471" alt="Untitled Diagram" src="https://github.com/user-attachments/assets/e5e1722a-6567-45d4-ac7e-468595fb1b39" />


Teste rulate inital:

<img width="631" height="769" alt="image" src="https://github.com/user-attachments/assets/1761dbc9-6b89-49b8-9a64-80d6c0563672" />

Coverage:

<img width="684" height="890" alt="image" src="https://github.com/user-attachments/assets/097eb30e-9765-404a-bc1a-95b622b6b5b4" />

<img width="901" height="195" alt="image" src="https://github.com/user-attachments/assets/3e4206ae-fd3a-4bc2-9d50-8ce836c3d8a0" />


Mutation:

<img width="1623" height="510" alt="image" src="https://github.com/user-attachments/assets/2fbb4ff5-98b0-4a87-96fb-aa4d7eb81fbd" />


Teste rulate dupa acoperirea cazurilor gasite de generatorul de mutanti:

Coverage:

<img width="731" height="315" alt="image" src="https://github.com/user-attachments/assets/4cbe6d9b-04a1-49b5-aa53-320698783eb6" />


<img width="1915" height="254" alt="image" src="https://github.com/user-attachments/assets/19a4ccad-94d2-47e6-ae66-cc7f8e0f0958" />


Mutation:

<img width="1716" height="454" alt="image" src="https://github.com/user-attachments/assets/27898742-de9f-4712-b995-d861b01b7b19" />


