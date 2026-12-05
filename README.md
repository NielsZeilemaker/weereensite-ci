# weereensite-ci

Lange CI-jobs voor de sites van [weereensite.nl](https://weereensite.nl/). De sites zelf staan in een private
monorepo; deze repo is publiek zodat de lange runs geen betaalde Actions-minuten kosten.

Nu: de bots van [ik-oefen.nl](https://ik-oefen.nl/).

- `dagelijks-spel.yml`: elke nacht om 00:00 bouwt Claude een willekeurig open idee uit `ik-oefen/WENSLIJST.md`
  (skill `nieuw-spel`) en zet het op de branch `dev/ik-oefen`, te zien op https://dev.ik-oefen.nl/. Die push start
  in de monorepo het publiceren.
- `spelideeen.yml`: elke maandag zoekt Claude nieuwe spelideeën en vult de wenslijst aan (skill `spelideeen`).

Naar de echte site gaat een spel alleen met de hand.

De logs zijn openbaar. Daarom checken de workflows alleen de map van de site uit (sparse), draait Claude zonder
sleutel voor de monorepo, bevat het artifact alleen de nieuwe commit, en controleert een aparte job wat er gepusht wordt.

Geheimen: `CLAUDE_CODE_OAUTH_TOKEN` (`claude setup-token`) en `WEEREENSITE_DEPLOY_KEY` (private SSH-sleutel van
een deploy key met schrijfrechten op alleen de monorepo).
