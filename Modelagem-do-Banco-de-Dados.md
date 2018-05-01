1. Modelou-se o Banco de Dados por meio da ferramenta MySQLWorkbench.
"/BANCO DE DADOS/BD_Mapa_da_desordem.png"
2. Gerou-se o MySQL script (mapadadesordemMy.sql) clicando no menu "File" > "Export" > "Forward Engineer SQL CREATE script..."
3. Converteu-se o script MySQL para o script PostgreSQL compatível, por meio do script Python [https://code.google.com/p/mysql-workbench-to-postgres](https://code.google.com/p/mysql-workbench-to-postgres):
```
    ./exporter.py mapadadesordemMy.sql mapadadesordemPg.sql --schema public
```