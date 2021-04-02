# Funkcionalita
Jednoduchý program pro práci s FTP serverem

Program umí
* Navázat spojení s FTP serverem
* Navigace adresářovou strukturou FTP serveru
* Pracovat se soubory
* * > Nahrát soubor
* * > Stáhnout soubor
* * > Smazat soubor
* > Přejmenovat soubor
* Pracovat se složkama
* > Vytvořit složku
* > Smazat složku
* > Otevřít složku
## Přihlášení
![Přihlaseni](https://lajtkep.dev/public/Untitled5.png)<br>
Do ftp klienta se dá jednoduše přihlásit za pomoci FTP uživatelského jména, hesla, a adresy serveru.<br>
## Hlavní UI
![Přihlaseni](https://lajtkep.dev/public/Untitled4.png)<br>
FTP klient má velmi jednoduché UI.<br>
### Hlavní UI - SidePanel
![UI1](https://lajtkep.dev/public/UI1.png) <br>
Na pravé straně jsou tlačítka
* **O krok dozadu** - Vrátí uživatele do adresáře, kde byl předtím.
![krokDozadu](https://ctrlv.cz/shots/2021/03/30/xKJt.png) <br>
* **Nahrát soubor** - Nahraje soubor do této složky <br>
![upload1](https://lajtkep.dev/public/upload01.png) <br>
![uploadSelect](https://lajtkep.dev/public/Untitled2.png) <br>
![upload2](https://lajtkep.dev/public/Untitled.png) <br>
![upload3](https://lajtkep.dev/public/upload02.png) <br>
* **Vytvořit adresář** - Vytvoří adresář v téíto složce <br>
![UI1](https://lajtkep.dev/public/createAdresar_B41.png) <br>
![UI1](https://lajtkep.dev/public/Untitled99.png) <br>
![UI1](https://lajtkep.dev/public/createAdresar.png) <br>
<br>

### Hlavní UI - Přehled souborů/adresářů
![UI2](https://lajtkep.dev/public/UI2.png) <br>
Adresář
* **Jméno adresáře**<br>
![jmenoAdresare](https://ctrlv.cz/shots/2021/03/30/KVKX.png) <br>
* **Přejmenovat** - Přejmenuje adresář<br>
![adresarCreateDone](https://lajtkep.dev/public/createAdresar.png) <br>
![renameDialog](https://ctrlv.cz/shots/2021/03/29/3aAB.png) <br>
![renameDone](https://ctrlv.cz/shots/2021/03/29/ZoPQ.png) <br>
* **Otevřít** - Otevře tento adresář <br>
![otevritAdresarB4](https://ctrlv.cz/shots/2021/03/29/VTIC.png) <br>
![otevritAdresarAfter](https://ctrlv.cz/shots/2021/03/29/H7zy.png) <br>
* **Odstranit** - Odstraní adresář, pokud je prázdný <br>
![adresarCreate](https://lajtkep.dev/public/createAdresar.png) <br>
![adresarCreateDialog](https://lajtkep.dev/public/deleteAdresar.png) <br>
![adresarCreateDone](https://lajtkep.dev/public/createAdresar_B41.png) <br>
<br>

Soubor
* **Jméno adresáře** <br>
![souborName](https://ctrlv.cz/shots/2021/03/30/kqPA.png) <br>
* **Velikost** <br>
![soluborSize](https://ctrlv.cz/shots/2021/03/30/8H7q.png) <br>
* **Stáhnout** - Stáhne tento soubor <br>
![download](https://ctrlv.cz/shots/2021/03/30/RZ5J.png) <br>
![download1](https://ctrlv.cz/shots/2021/04/02/JFpk.png) <br>
![download2](https://ctrlv.cz/shots/2021/04/02/oal9.png) <br>
![download3](https://ctrlv.cz/shots/2021/04/02/3Nbz.png) <br>
* **Přejmenovat** - Přejmenuje sobor <br>
![renameFile](https://ctrlv.cz/shots/2021/03/30/LBmr.png) <br>
![renameFile1](https://ctrlv.cz/shots/2021/04/02/Dv3M.png) <br>
![renameFile2](https://ctrlv.cz/shots/2021/04/02/BqMM.png) <br>
![renameFile3](https://ctrlv.cz/shots/2021/04/02/hYCT.png) <br>
* **Odstranit** - Odstraní tento soubor <br>
![delete](https://ctrlv.cz/shots/2021/03/30/h6Su.png) <br>
![delete1](https://ctrlv.cz/shots/2021/04/02/cGOD.png) <br>
![delete2](https://ctrlv.cz/shots/2021/04/02/HEQH.png) <br>
![delete3](https://ctrlv.cz/shots/2021/04/02/I0OQ.png) <br>

### Infobar
<br>