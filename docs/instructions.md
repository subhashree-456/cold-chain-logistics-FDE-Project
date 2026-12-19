# Ingesting data

- Download the dataset from 'D:\Cold-Chain-Logistics\Data\source\data.txt'
- Create and EC2 instance > docker container > mcr.microsoft.com/mssql/server:2022-latest
Spin up the Legacy MSSQL Server


docker run -e "ACCEPT_EULA=Y" \
-e "MSSQL_SA_PASSWORD=YourStrongPassword123!" \
-p 1433:1433 \
--name legacy-mssql \
-d mcr.microsoft.com/mssql/server:2022-latest


- install the requirements: pip install -r requirements.txt