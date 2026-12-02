# Skúška integrovanej grafiky vo Windows

Otvor tento postup na mobile pred reštartom počítača. Ak má doska ASUS a procesor podporu integrovanej grafiky, postupuj podľa týchto krokov.

1. Pred vstupom do UEFI nechaj monitor zapojený v samostatnej grafickej karte. Ak sa UEFI neotvorí samo, pri štarte stlač **Delete** alebo **F2**.
2. Ak je menu čitateľné, prejdi cez **F7** do rozšíreného režimu. Otvor **Advanced → System Agent (SA) Configuration → Graphics Configuration**. Nastav **iGPU Multi-Monitor** na **Enabled** a ulož cez **F10**. [Postup ASUS s obrázkami](https://www.asus.com/support/faq/1045574/)
3. Keď nabehne Windows, prepoj obrazový kábel monitora do **DisplayPortu alebo HDMI na základnej doske**, vedľa USB portov. Ak tam obraz nenabehne, vráť kábel do samostatnej grafickej karty.
4. Pri návrate do chatu povedz, či bolo UEFI čitateľné, či sa objavilo rušenie obrazu a či monitor po prepojení ukázal Windows. Ak je menu nečitateľné, nastavenia nemeň naslepo.

Na overenie, ktorá grafika obsluhuje monitor, otvor **Nastavenia → Systém → Obrazovka → Rozšírená obrazovka**. Najprv over funkčný obraz cez integrovanú grafiku. Potom možno dočasne vypnúť samostatnú grafiku vo Windows a porovnať stabilitu pri bežnej práci.
