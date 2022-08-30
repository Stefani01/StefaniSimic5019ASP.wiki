Korisnici se loguju preko username i password. Lozinka za svakog korisnika je lozinka123*

Podeševanje baze podataka
1. Način - Migracije i Seeder
2. Način - Skripta

## I  Migracije i Seeder
U SSMS-u napraviti praznu bazu sa imenom ProjectASP.
Unutar DataAccess/ProjectDbContext zakomentarisati konstruktor koji prihvata parametre, a otkomentarisati konstruktor bez parametara, kao i metod OnConfiguring. U navedenom metodu izmeniti SQL string za konekciju u skladu sa lokalnim SQL serverom.

![Screenshot 2022-08-30 090507](https://user-images.githubusercontent.com/58820483/187403857-d43f29c3-2875-401b-8dbd-e0e2b1090a13.png)

U okviru Service.cc

![Screenshot 2022-08-30 090416](https://user-images.githubusercontent.com/58820483/187403966-b7c4a516-54cd-48d7-adee-8e8d594f5aaa.png)

POST metodom ka adresi /api/initialData vrsi se upis inicijalnih podataka u bazu.

## II Skripta
U SSMS-u napraviti praznu bazu sa imenom ProjectASP.
Pokrenuti prilozenu skriptu.
