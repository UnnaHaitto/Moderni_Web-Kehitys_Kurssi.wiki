Toteuta HTML5-sovellus, jolla voi selata erilaisia asiakirjoja ja kommentoida niitä. Sovellus on kokonaan AJAX-pohjainen - koko sivua ei ladata uudelleen lainkaan.

HTML-pohjan, CSS-tiedoston ja tietokannan tuontitiedoston löydät paketista kommentointisivusto.zip. Luettavaa asiakirjaa voi vaihtaa ylälaidan pudotusvalikosta. Tämä lataa myös kyseisen asiakirjan kommentit. Jos valittuna on "kaikki asiakirjat", näytä mallin mukainen asiakirjaluettelo sivulla. Napsauttamalla asiakirjan laatikkoa luettelossa voi myös avata kyseisen asiakirjan. Kommenttia lähetettäessä vain kommenttiosio päivitetään. 

Tarvitset seuraavat tiedostot

PHP-sivu, joka hakee asiakirjan kannasta id-numeron perusteella (tai kaikki, jos ei id-numeroa)
PHP-sivu, joka hakee asiakirjaan littyvät kommentit asiakirjan id-numeron perusteella.
PHP-sivu, joka tallentaa käyttäjän lähettämän kommentin kantaan
tasan yksi HTML-sivu tietojen näyttämiseen (valmiina paketissa, poista vain asemointiesimerkit)
JS-tiedosto, joka sisältää tarvittavan jQuery-koodin käskyttämään muita tiedostoja