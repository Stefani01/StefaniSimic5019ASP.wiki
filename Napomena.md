Podeševanje baze podataka
1. Način - Migracije i Seeder
2. Način - Skripta

## I  Migracije i Seeder
U SSMS-u napraviti praznu bazu sa imenom ProjectASP.
Unutar DataAccess/ProjectDbContext zakomentarisati konstruktor koji prihvata parametre, a otkomentarisati konstruktor bez parametara, kao i metod OnConfiguring. U navedenom metodu izmeniti SQL string za konekciju u skladu sa lokalnim SQL serverom.
U okviru Service.cs

// ovde slika

POST metodom ka adresi /api/initialData vrsi se upis inicijalnih podataka u bazu.

## II Skripta
U SSMS-u napraviti praznu bazu sa imenom ProjectASP.
Pokrenuti prilozenu skriptu.
// napraviti skriptu
