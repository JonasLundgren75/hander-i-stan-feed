# Händer i stan – offentlig evenemangsfeed

Det här är **enbart den offentliga datapubliceringen** för Händer i stan. Den privata importkoden, API-inloggningar och diagnostik finns inte här.

- `events.json` skapas och uppdateras av det privata, kvalitetssäkrade importflödet, när det har fått begränsad skrivrättighet till just detta repo.
- Feeden visar endast **Idag och Imorgon** i tidszonen Europe/Stockholm.
- Varje evenemang har källhänvisning och arrangörens webblänk.
- Källor: Tickster, Göteborg & Co och Göteborgs Stad.
- API-nycklar och hemliga autentiseringsuppgifter ska **aldrig** placeras i det här offentliga repot.

## Driftstatus

GitHub Pages är aktiverat, men `events.json` finns inte förrän den första godkända automatiska publiceringen har slutförts. När den är publicerad bör den kunna läsas på:

https://jonaslundgren75.github.io/hander-i-stan-feed/events.json

Den privata importen ska stoppa publicering om kvalitetskontrollen misslyckas.
