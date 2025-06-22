Project - Artwork - 270Degrees

## Performance Audit

### 1. Lighthouse Performance Test
* Home <br>
> ![image](https://github.com/user-attachments/assets/58dbff9a-1c82-4be3-bfd2-c9de8cfb73d0)
* Geslaagde Controles
> ![image](https://github.com/user-attachments/assets/555f4a08-9656-4573-8b8f-7f02f480a729)
* Art <br>
> ![image](https://github.com/user-attachments/assets/39f10304-f31d-45d8-8027-4baa14c1a35e)
* Geslaagde Controles <br>
> ![image](https://github.com/user-attachments/assets/b890a5ea-8afc-4804-9325-17af5320759a)
* Details ( algemeen lage score ivm 3D viewer, was ook bij een medestudent die aan dit project werkte ) <br>
> ![image](https://github.com/user-attachments/assets/614dcb4e-1a83-4b85-bb48-93a2fbaf65f8)
* Geslaagde Controles <br>
> ![image](https://github.com/user-attachments/assets/0ebd3331-fc83-4fbc-bd43-7de74f37e3b4)
* Favorites <br>
> ![image](https://github.com/user-attachments/assets/2264aba9-2176-4da2-b324-aaf092ab642b)
* Geslaagde Controles <br>
> ![image](https://github.com/user-attachments/assets/3ca2bcdd-da5d-4163-b3ec-635b670def6f)

> Problemen

📄 **Home: Algemene optimalisaties nodig**

* Afbeeldingen zijn te groot en niet modern geoptimaliseerd (WebP).
* De server reageert traag (1.3 seconden).
* CSS en JavaScript bevatten veel ongebruikte code.
* Blokkerende scripts vertragen de zichtbare content.
* Geen `width` en `height` bij afbeeldingen zorgt voor verschuivingen.
* Tekstcompressie staat niet aan.
* Browsercache kan beter worden ingesteld.

---

📄 **Art: Zware pagina met grote vertraging**

* Laadtijd van hoofdcontent (LCP) is extreem traag (22 seconden).
* Grote afbeeldingen vertragen de laadtijd sterk (tot 17 MB aan besparing).
* Veel ongebruikte CSS/JS en inefficiënte afbeeldingen.
* 12 scripts worden niet gecachet.
* Grote totale downloadgrootte (bijna 20 MB).
* 4 lange taken blokkeren de browser.

---

📄 **Details: Trage JavaScript en zware scripts van derden**

* JavaScript duurt lang om uit te voeren (2.5 sec).
* Code van derden blokkeert de hoofdtaken (1.9 sec vertraging).
* HTTP/2 ontbreekt bij 7 verzoeken.
* Afbeeldingen kunnen veel lichter.
* 10 lange taken blokkeren de site.
* Blokkerende scripts en netwerkverzoeken vertragen weergave.

---

📄 **Favorites: Meest efficiënte van de vier, maar nog verbeterpunten**

* Kleinere vertraging bij serverreactie (660 ms).
* Veel kleine dingen op te schonen: ongebruikte CSS/JS, verkeerde afbeeldingsformaten, cachebeleid.
* 5 layoutverschuivingen door ontbrekende afmetingen bij afbeeldingen.
* Minder grote optimalisaties nodig dan bij de andere pagina’s.

---

* ✍️ Conclusie

> Veel pagina’s hebben vertraging door grote of niet-geoptimaliseerde afbeeldingen, ongebruikte CSS/JS, en traag ladende scripts. Verbeterpunten zijn: afbeeldingen verkleinen en als WebP aanbieden, `width` en `height` instellen, serverreactietijd verkorten, blokkerende scripts vermijden, en browsercache correct instellen.

Laat me weten als je er ook iconen, kleuren of scorebalkjes aan wilt toevoegen voor visuele duidelijkheid.


### 2. PageSpeed Insights

### 3. WebPageTest