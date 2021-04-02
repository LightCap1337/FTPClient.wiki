# Aplikace 
Naprogramovaná za pomoci technologie winForms™

## Formy
### Login Form
Slouží pro přihlášení do aplikace. Po zadání jména a hesla se zavolá FTPHelper a pokusí se přihlásit, pokud je úspěšný, tak se dané údaje uloží a spustí se Client form, pokud ne vyskočí hláška a uživatel má znova možnost se přihlásit<br>
![cf](https://ctrlv.cz/shots/2021/04/02/2Ugi.png)<br>
### Client Form
Po spuštění se naplní DirectoryView komponentou, která slouží pro výpis všech položek v adresáři<br>
![lf](https://ctrlv.cz/shots/2021/04/02/7nRL.png)<br>
## User Controly
### DirectoryView
Hlavní stavební kámen této aplikace, skrze tento user control se dá navigovat celým FTP serverem a při vytvoření se naplní DirectoryItem komponentama, které slouží k manipulaci se soubory/adresáři<br>
![di1](https://ctrlv.cz/shots/2021/04/02/FBLR.png)<br>
### DirectoryItem
Je user control, který umožňuje uživateli pracovat se soubory a adresáři<br>
Před inicializací je větší a po inicializaci se smrskne a schová tlačítka, která k němu nepatří<br>
![di](https://ctrlv.cz/shots/2021/04/02/vvpb.png)<br>
### LoadingOverlay
Slouží k upozornění uživatele na to, že se něco načítá
Je schopný zobrazovat jak nekonečný loading tak i loading s progresem<br>
Pří 0% progresu<br>
![lo](https://ctrlv.cz/shots/2021/04/02/Ql1K.png)<br>
Při 30% progresu<br>
![lo1](https://ctrlv.cz/shots/2021/04/02/FEpy.png)<br>
Pokud progres není vyžadován je ten progresBar schovaný
## Pomocné třídy 
### FTP Helper
Hlavní stavební kámen práce s FTP serverem.
Metody, které můžou trvat dlouho jsou psány v tzv. Táskách, aby se zamezilo zamrzání aplikace a také se nahlašuje progres pokud by ta akce trvala dlouho.
![DownloadFileMEtoda](https://ctrlv.cz/shots/2021/04/02/A4iS.png)
### Helper
má dvě pomocné metody
* Převod b na -> B, KB, MB, GB, TB
* Práce s URL