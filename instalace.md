potřebujeme S6:
```
wget https://update.specifysoftware.org/Specify_unix_64.sh
sh Specify_unix_64.sh -q -dir ./Specify6.8.03
sudo ln -s $(pwd)/Specify6.8.03 /opt/Specify
```

potom MySQLv11
```
docker compose up -d mysql phpmyadmin
```

potom SP_Wizard_64 - vytvoří primární strukturu databáze
- IT user name - tím myslí db usera s širokými právy = root/root
- Master user = db user který bude aplikace používat pro přístup k db = petr/123456789 - ale wizard mu dá práva loginu jen z localhost, je potřeba změnit na %
- User Login Info = asi první uživatel = user/123456789

a finále přidáme i S7 v kontejneru
```
docker compose up -d 
```

