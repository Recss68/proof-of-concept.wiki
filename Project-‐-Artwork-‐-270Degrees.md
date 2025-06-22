Project - Artwork - 270Degrees

## Performance Audit

### 1. Lighthouse Performance Test
* Home
> ![image](https://github.com/user-attachments/assets/58dbff9a-1c82-4be3-bfd2-c9de8cfb73d0)
* Geslaagde Controles
> ![image](https://github.com/user-attachments/assets/555f4a08-9656-4573-8b8f-7f02f480a729)
* Art
> ![image](https://github.com/user-attachments/assets/39f10304-f31d-45d8-8027-4baa14c1a35e)
* Geslaagde Controles 
> ![image](https://github.com/user-attachments/assets/b890a5ea-8afc-4804-9325-17af5320759a)
* Details ( algemeen lage score ivm 3D viewer, was ook bij een medestudent die aan dit project werkte ) 
> ![image](https://github.com/user-attachments/assets/614dcb4e-1a83-4b85-bb48-93a2fbaf65f8)
* Geslaagde Controles 
> ![image](https://github.com/user-attachments/assets/0ebd3331-fc83-4fbc-bd43-7de74f37e3b4)
* Favorites 
> ![image](https://github.com/user-attachments/assets/2264aba9-2176-4da2-b324-aaf092ab642b)
* Geslaagde Controles 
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


### 2. PageSpeed Insights
* Home
> ![image](https://github.com/user-attachments/assets/7c3c01e4-8c67-4d01-83b3-2385db7c5e3b)
* Geslaagde Controles
> ![image](https://github.com/user-attachments/assets/338bcf4d-e2e5-4499-8df0-e7b5c726f75e)
* Art
> ![image](https://github.com/user-attachments/assets/ac8b056c-ab81-4549-8ee4-6a4c1caca310) 
* Geslaagde Controles 
> ![image](https://github.com/user-attachments/assets/f714dd7c-3560-43fc-9dba-cffb5189fb0c)
* Details ( algemeen lage score ivm 3D viewer, was ook bij een medestudent die aan dit project werkte ) 
> ![image](https://github.com/user-attachments/assets/09a32b58-9a17-40ba-a909-1bd6b38db9f1)
* Geslaagde Controles 
> ![image](https://github.com/user-attachments/assets/5238fd52-e5bd-4e0d-b878-f25bb14eedd0)
* Favorites 
> ![image](https://github.com/user-attachments/assets/0b5b6e12-6961-4b7e-b1af-ebc354b08016)
* Geslaagde Controles 
> ![image](https://github.com/user-attachments/assets/cda2b5e9-9db8-4bf4-a284-57a47cc76fad)


> Problemen

📄 **Home : Basisprestaties oké, maar nog ruimte voor verbetering**

* Afbeeldingen zijn te groot en niet in moderne formaten (WebP).
* Serverreactie is traag (1.450 ms).
* Sommige scripts blokkeren de weergave (vertraging 230 ms).
* Geen `width`/`height` op afbeeldingen zorgt voor verspringingen.
* Ongebruikte CSS/JS neemt ruimte in.
* Cacheinstellingen en font-weergave kunnen beter.

---

📄 **Art: Zeer zware pagina met veel optimalisaties nodig**

* 18 MB aan afbeeldingen is te groot — optimaliseer of comprimeer ze.
* 12 scripts zijn niet gecachet, wat zorgt voor herhaald downloaden.
* Lazy loading vertraagt het tonen van de hoofdfoto.
* Veel ongebruikte code, en netwerkverkeer is te zwaar (19.5 MB).
* Serverreactie duurt lang (2.370 ms).
* Verschillende layoutverschuivingen en taken blokkeren het laden.

---

📄 **Details: Traagste pagina tot nu toe**

* Derde partij scripts blokkeren de browser tot 6 seconden (!).
* JavaScript en afbeeldingen laden te traag (3+ seconden).
* Serverreactie is traag (2.800 ms).
* 5 layoutverschuivingen maken de interface onstabiel.
* 9 lange taken blokkeren de paginaweergave.
* Totale downloadgrootte is te groot (3.4 MB).

---

📄 **Favorites: Iets beter, maar nog steeds verbeterpunten**

* Afbeeldingen zijn niet geoptimaliseerd (0.5 MB besparing mogelijk).
* Lazy loading zorgt dat de hoofdfoto laat verschijnt.
* Serverresponse is langzaam (1.920 ms).
* 4 bronnen missen caching en blokkeren de pagina.
* Layoutverschuivingen komen nog voor (3 gevonden).
* Fonts en ongebruikte JS/CSS moeten geoptimaliseerd worden.

---

* ✍️ Conclusie

> Veel pagina’s laden traag door te grote afbeeldingen, traag reagerende servers, ongebruikte code en scripts die het laden blokkeren. Belangrijke verbeteringen zijn: afbeeldingen verkleinen en als WebP aanbieden, layoutverschuivingen voorkomen, font-instellingen optimaliseren, en caching goed instellen. Sommige pagina’s worden sterk vertraagd door scripts van derden of lazy loading.


### 3. WebPageTest
> ![image](https://github.com/user-attachments/assets/053a735e-9fe3-4b94-be17-c19e1953432b)
