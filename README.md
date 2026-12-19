# Ajo AR

Ajonavigointi selaimessa: oma sijainti, haku, kallistettu 3D-satelliittikartta, jonka päällä on 3D-nuolet (AR-tyyliin) mutkissa ja risteyksissä. Perillä highscore (ETA vs. saapumisaika, keskinopeus, huippunopeus), ja historiasta reitin voi ajaa uudelleen ghostia vastaan. Kameraa ei käytetä.

Avaa iPhonen Safarilla: https://ansuukko.github.io/ajo-ar-web/

Palvelut: Esri World Imagery (satelliittikuva), Photon / Nominatim (haku), OSRM-demopalvelin (reititys). Ne ovat ilmaisia ja tarkoitettu kevyeen käyttöön.

Pidä katse tiessä ja puhelin telineessä.

## Yhteisajo

Ryhmä luodaan esikatselun "Yhteisajo"-napista, ja muut liittyvät viisimerkkisellä koodilla tai kutsulinkillä (`?ryhma=KOODI`). Viestit kulkevat julkisen MQTT-välittäjän kautta WebSocketilla (oletuksena broker.emqx.io, varalla HiveMQ ja test.mosquitto.org), joten tiliä tai omaa palvelinta ei tarvita. Huom: julkisella välittäjällä viestit eivät ole yksityisiä, ja kuka tahansa koodin tietävä voi nähdä ryhmän sijainnit. Testausta varten välittäjän voi vaihtaa parametrilla `?broker=ws://localhost:8883`.
