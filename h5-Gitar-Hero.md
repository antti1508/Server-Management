# h5 Gitar Hero

## x) Lue ja tiivistä

### Tiivistelmä: Chacon and Straub 2014: Pro Git, 2ed: 1.3 Getting Started - What is Git?

- **Snapshots:** Git tallentaa projektista snapshotin. Muuttumattomista tiedostoista tallennetaan vain viittaus aiempaan versioon.
- **Paikallinen toiminta:** Koko projektin historia on paikallisella levyllä, joten historian selaaminen ja commitointi onnistuvat nopeasti ja myös ilman verkkoyhteyttä.
- **Tiedon eheys:** Kaikki Gitin tietokantaan tallennettava data tarkistetaan SHA-1-tiivisteellä, jolloin tiedostoja ei voi muuttaa tai korruptoida huomaamatta.
- **Datan lisääminen:** Suurin osa Gitin toiminnoista vain lisää tietoa tietokantaan poistamisen sijaan, joten kerran commitoitua dataa on vaikea hukata.
- **Kolme tilaa ja aluetta:** Tiedosto on joko modified-, staged- tai committed-tilassa. Nämä vastaavat kolmea aluetta: working tree, staging area ja Git directory.

**Oma havainto:** Juuri staging area tekee Gitistä joustavan, koska sen avulla muutoksista voi poimia commitiin vain yhteen asiaan liittyvät tiedostot. Arkikäytössä `git add --all` on nopea, mutta tiimityössä se voi niputtaa yhteen liian monta eri muutosta kerralla.

(Chacon & Straub 2014)

### Komennon `git add --all && git commit; git pull && git push` selitys

- `git add --all` (tai `git add -A` / `git add .`) siirtää kaikki working treen muutokset (uudet, muokatut ja poistetut tiedostot) staging areaan seuraavaa committia varten.
- `&&` suorittaa seuraavan komennon vain, jos edellinen komento onnistui.
- `git commit` tallentaa staging areassa olevat muutokset pysyvästi paikalliseen Git-tietokantaan. Ilman `-m`-vipua avautuu tekstieditori commit-viestiä varten.
- `;` erottaa komennot toisistaan niin, että seuraava komento ajetaan riippumatta edellisen onnistumisesta.
- `git pull` hakee muutokset repositoriosta ja yhdistää ne paikalliseen branchiin.
- `git push` lähettää paikalliset commitit repositorioon muiden saataville.

(Chacon & Straub 2014; Git s.a.; GNU Project s.a.)

## a) Online.

Aloitin tehtävän luomalla uuden repositorion, jonka nimessä on sunshine (<https://github.com/antti1508/Server-Management-Sunshine>). Luontivaiheessa määritin repositoriolle asetukset, joita oltiinkin käyty läpi aikaisemmilla luennoilla. Kirjoitin lyhyen descriptionin, lisäsin `README.md`-tiedoston sekä valitsin lisenssin GNU 3.0. Alempana on kuva valitsemistani asetuksista.

<img width="1132" height="939" alt="image" src="https://github.com/user-attachments/assets/8a96b071-b468-4ee8-892d-2d3efccef057" />

Kuva 1. Repositorion asetukset.

## b) Dolly.

Tein repositorion kloonausta varten kansion `GitarHero` ja kloonasin repositorion itselleni SSH:n yli komennolla `git clone git@github.com:antti1508/Server-Management-Sunshine.git`. Seuraavaksi siirryin kloonaamaani kansioon komennolla `cd Server-Management-Sunshine` ja muokkasin `README.md`-tiedostoa komennolla `nano README.md`. Kirjoitin tiedostoon uuden rivin, jossa lukee `"This addition was made by Antti with git over SSH."`. Kun olin muokannut tiedostoa, ajoin komennot `git add .`, `git commit` ja `git push`, jonka jälkeen muutokset näkyivät verkossa.

<img width="2360" height="766" alt="image" src="https://github.com/user-attachments/assets/fe4bdf23-84a1-457b-9076-9f4a8e2bc55f" />

Kuva 2. Kloonattu repositorio.

<img width="2529" height="1291" alt="image" src="https://github.com/user-attachments/assets/67074e3b-8014-44d7-a4ec-c1a839e8617f" />

Kuva 3. Muutokset verkossa.

## c) Doh!

Korvasin `README.md`-tiedoston sisällön kokonaan tekstillä `"README has been destroyed"` ja ajoin sen stagingiin komennolla `git add .`. Tämän jälkeen en kuitenkaan ajanut committia vaan komennon `git reset --hard`. Alempana on kuva prosessista:

<img width="1419" height="716" alt="image" src="https://github.com/user-attachments/assets/05bd2418-1a65-44fa-9e01-edf624a2a0b9" />

Kuva 4. `git reset --hard` käytössä.

Kuvassa värit kuvaavat seuraavaa:
- **Sininen:** Tiedosto, kun muutoksia alettiin tekemään.
- **Punainen:** Muutettu ja stagettu tiedosto.
- **Vihreä:** `git reset --hard` -komennon jälkeen tiedosto on ennallaan.

## d) Tukki.

Ajoin seuraavaksi komennon `git log --patch` ja sain tulosteeksi lokia. Avaan seuraavan kuvan jälkeen lokia tarkemmin:

<img width="2356" height="863" alt="image" src="https://github.com/user-attachments/assets/b182e05c-1cff-46b8-b13a-3aead7cd3709" />

Kuva 5. Komennon `git log --patch` tuloste.

Kuvassa värit näyttävät seuraavaa:
- **Sininen:** `fff4f21f787b48a12f9ca30b6a472538c5ba23d` on commitin yksilöllinen tunniste. `Author` näyttää commitin tekijän nimen ja sähköpostiosoitteen, ja tiedot ovat oikein. `Date` kertoo commitin tarkan aikaleiman.
- **Keltainen:** Kohdassa näkyy commitin viesti eli lyhyt kuvaus siitä, mitä commitissa tehtiin – tässä lokissa se on `"Modified README.md"`.
- **Vihreä:** Yläosa kertoo, mitä tiedostoa on muokattu (`README.md`) ja miten rivimäärä muuttui (2 rivistä 4 riviin). Alaosassa näkyy tiedoston sisältö: mustat rivit ovat ennallaan pysynyttä tekstiä, ja vihreällä `+`-merkillä alkavat rivit ovat tällä kerralla lisättyjä uusia rivejä.

(Git s.a.)

## e) Gitanbile.

Lisäsin `ansible`-kansion versionhallintaan komennolla `git init` kansion sisällä. Tämän jälkeen muutin Ansiblessa asennusrooliani ja lisäsin sinne uuden paketin `ufw`.

Tämän jälkeen ajoin Ansible-playbookin komennolla `ansible-playbook site.yml` ja sain muutoksia. Seuraavaksi lisäsin muutokset versionhallintaan komennoilla `git add .` ja `git commit`.

<img width="1880" height="946" alt="kuva" src="https://github.com/user-attachments/assets/3e111566-5bd3-41ee-a4b7-3dd2f6c86b87" />

Kuva 6. Muutokset Ansiblessa.

<img width="1204" height="372" alt="kuva" src="https://github.com/user-attachments/assets/d712ea75-f2e7-433c-8991-afa8cf342f91" />

Kuva 7. `git commit` ansible-kansiossa.

## f) Hae pari projektiin Moodlen keskustelusta.

Projekti on jo palautettu ja esitetty, eli tämä on valmis.

## g) Vapaaehtoinen: Se toinen järjestelmä

Päätin asentaa Gitin PC:lleni, joka käyttää Windows 11 -käyttöjärjestelmää. Asensin Gitin installerin osoitteesta <https://git-scm.com/install/windows>. Kun installerin haku verkosta oli valmis, ajoin installerin tietokoneella. Itse asennuswizardi oli aikalailla nextin näpyttelyä, vaihdoin vain default text editorin.

Gitin avauduttua asennuksen jälkeen kokeilin vielä kloonata `Server-Management-Sunshine`-repositorion testin vuoksi, alempana kuva:

<img width="1270" height="1049" alt="image" src="https://github.com/user-attachments/assets/592e91d9-8e98-4dc6-9a08-a2c1e826c6c8" />

Kuva 8. Kloonattu repositorio Gitin Windows-versiolla.

## h) Vapaaehtoinen: Yhteistyötä

Tämän teinkin jo tunnilla: annoin kahdelle kaverilleni oikeudet `test`-repositorioon, jonne he saivat lisättyä tiedostoja, ja kokeilimme myös Gitin kautta komennot `git add`, `git commit`, `git pull` & `git push`.

<img width="2543" height="1111" alt="image" src="https://github.com/user-attachments/assets/66e1a152-27e8-40d9-b29a-cbd0150f6529" />

Kuva 9. Muiden commitit GitHubissa.

## Lähteet

Chacon, S. & Straub, B. 2014. Pro Git. 2nd ed. Apress. Luettavissa: <https://git-scm.com/book/en/v2>. Luettu: 2.12.2026.

Git s.a. Git Reference Manual. Luettavissa: <https://git-scm.com/docs>. Luettu: 2.12.2026.

GNU Project s.a. Bash Reference Manual. Free Software Foundation. Luettavissa: <https://www.gnu.org/software/bash/manual/>. Luettu: 2.12.2026.

Karvinen, T. 2026a. Palvelinten hallinta. Luento 26.11.2026. Haaga-Helia ammattikorkeakoulu. Helsinki.

Karvinen, T. 2026b. Palvelinten hallinta. Luettavissa: <https://terokarvinen.com/palvelinten-hallinta/>. Luettu: 27.11.2026.
