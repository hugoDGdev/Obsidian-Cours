
### 1.1 - Créer la base de données
![[Pasted image 20260226085655.png]]
### 1.2 - appellation
![[Pasted image 20260226092122.png]]
### 1.3 - cepage
![[Pasted image 20260226092625.png]]
### 1.4 - cepage_arome
```sql
CREATE TABLE cepage_arome(
    cepage VARCHAR(25),
    arome VARCHAR(40),
    PRIMARY KEY (cepage, arome),
    FOREIGN KEY (cepage) REFERENCES cepage(cépage)
); 
```
![[Pasted image 20260226093115.png]]

### 1.5 - Type énuméré 
![[Pasted image 20260226093226.png]]

### 1.6 - qualite
```sql
CREATE TABLE qualite(
    nom_appellation VARCHAR(40),
    cépage VARCHAR(25),
    millésime INTEGER,
    qualité note,
    PRIMARY KEY (nom_appellation, cépage, millésime),
    FOREIGN KEY (nom_appellation) REFERENCES appellation(nom_appellation),
    FOREIGN KEY (cépage) REFERENCES cepage(cépage)
); 
```
![[Pasted image 20260226093852.png]]

### 1.7 - CSV
- appellation : ![[Pasted image 20260226094542.png]]
- cepage :![[Pasted image 20260226094617.png]]
- cepage_arome : ![[Pasted image 20260226094633.png]]
- qualite :![[Pasted image 20260226094655.png]]

### 1.8 - Diagramme entité-relation
![[Pasted image 20260226094817.png]]

### 1.9.2 - SELECT
1. Cépages blancs
```sql
select * from cepage where couleur = 'Blanc'
```
![[Pasted image 20260226095142.png]]
2. Colonne arome de cepage_arome pour Pinot noir
```sql
select arome from cepage_arome where cépage = 'Pinot noir'
```
![[Pasted image 20260226095300.png]]
3. * qualité pour vins 2017 avec q >= *** triés par appellation
```sql
select * from qualite where qualité >= '***' and millésime = 2017 order by nom_appellation
```
![[Pasted image 20260226095634.png]]