## Modelagem do Banco de Dados
1. Modelou-se o Banco de Dados por meio da ferramenta **MySQLWorkbench**.
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/BD_Mapa_da_desordem.png)
2. Gerou-se o MySQL script (mapadadesordemMy.sql) clicando no menu "File" > "Export" > "Forward Engineer SQL CREATE script..."
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/Screen%20Shot%202018-04-30%20at%2019.22.47.png)

![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/Screen%20Shot%202018-04-30%20at%2019.23.36.png)

![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/Screen%20Shot%202018-04-30%20at%2019.23.45.png)

3. Converteu-se o script MySQL para o script PostgreSQL compatível, por meio do script **exporter.py**.  [Fonte: https://code.google.com/p/mysql-workbench-to-postgres ](https://code.google.com/p/mysql-workbench-to-postgres):
```
    ./exporter.py mapadadesordemMy.sql mapadadesordemPg.sql --schema public
```
## Criando o Banco de Dados
1. No **pgAdmin 4** criou-se o banco de dados chamado **projetoMDS**
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/Screen%20Shot%202018-05-01%20at%2010.45.54.png)
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/Screen%20Shot%202018-05-01%20at%2010.46.24.png)
## Acrescentando PostGis ao Banco de Dados

![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/POSTGIS.png)

## Importando Script SQL
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/Screen%20Shot%202018-04-30%20at%2023.46.54.png)

![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/Screen%20Shot%202018-04-30%20at%2023.49.34.png)