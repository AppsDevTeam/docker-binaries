docker-binaries

## composer

Composer projektu. S `PHP_IMAGE` v `.env` (tag appsdevteam/php bez varianty: řada `<minor>-<revize>`,
např. `PHP_IMAGE=8.5-15`, nebo přesné vydání `8.5.12-5-20261105`) běží
v jednorázovém kontejneru nad sdíleným image `appsdevteam/php:${PHP_IMAGE}-composer` - image si stáhne sám, projekt ho nebuildí
ani netaguje. Stejnou `PHP_IMAGE` má projekt ve `FROM` svého Dockerfile, takže composer
i runtime mají vždy stejnou verzi PHP.

```
composer install --no-dev
```

Bez `PHP_IMAGE` původní chování: composer v běžícím PHP kontejneru projektu (`de php`),
pro projekty na starších revizích appsdevteam/php, které composer v runtime ještě mají.

Na hostu jde povolit v sudoers bez hesla (`sudo -E composer ...`, stejně jako `de`):
`PHP_IMAGE` musí být jen řada, nebo verze, revize a volitelně datum, zbytek názvu image je pevný.
Řada je plovoucí tag: chybějící image si obálka stáhne, staženou kopii obnovuje `make docker-upd` (adt/make).
Omezení kontejneru jako u `dr` níže.

Do kontejneru jde jen adresář, ve kterém composer běží, a `PROJECT_ROOT/.composer`
jako `COMPOSER_HOME` (`/composer`): ten jen pro čtení, zapisovat jde jen do cache
`PROJECT_ROOT/.composer/cache` (sdílená mezi releasy; chybějící se založí pod volajícím, symlink mimo
`PROJECT_ROOT` nebo cizí vlastník = chyba). Do 3.26 to byl celý `PROJECT_ROOT`
i se secrets, které v něm leží mimo pracovní adresář. `.env`, `.composer` a `.ssh` pracovního adresáře jsou
překryté jako u yarn. Z prostředí jde do kontejneru jen `COMPOSER_*` (z `.env` nebo z prostředí
volajícího, jménem, kromě `COMPOSER_HOME`, `COMPOSER_CACHE_DIR` a `COMPOSER_RUNTIME_BIN_DIR`), ne
`.env` projektu ani zbytek prostředí - deploy (make) exportuje celý dešifrovaný `.env` releasu.

Pluginy (`allow-plugins`), skripty `composer.json` a kód vendoru, který spouští, běží v procesu
composeru, takže `auth.json` (tokeny k privátním repozitářům) i `COMPOSER_AUTH` vidí dál - composer
je ke stažení potřebuje. Nemůžou ho ale přepsat ani podstrčit `config.json` dalším instalacím.

## yarn

Yarn 4.18.1 (`lib/yarn-4.18.1.js`) v jednorázovém kontejneru `node:${NODE_VERSION:-current}`.
Při každém spuštění se zkopíruje do `.yarn/yarn.cjs` projektu (`yarnPath` v `.yarnrc.yml`),
verzi Yarnu tedy určuje tenhle balíček, ne projekt. `yarn3` je Yarn 3.2.0 pro starší projekty,
`yarn6` Yarn 6 (viz níže).

Yarn se spouští přes `node` (image Node 25+ už globální `yarn` ani corepack nemají). Síť hostu
dostává jen dev server (`yarn dev`, `yarn watch` - prohlížeč na hostu ho čeká na `localhost`),
instalace a build běží v běžné síti dockeru, takže skripty balíčků nevidí služby hostu na loopbacku.
`NODE_VERSION` v `.env` projektu může být připnutá digestem (`26.13.1@sha256:...`).

Do kontejneru jde jen adresář, ve kterém yarn běží (`/usr/src/app`), a cache Yarnu
`PROJECT_ROOT/.yarn` (`/usr/src/project/.yarn`, sdílená mezi releasy; chybějící se založí pod
volajícím, symlink mimo `PROJECT_ROOT` nebo cizí vlastník = chyba). Do 3.25 to byl celý
`PROJECT_ROOT` i se secrets, které v něm leží mimo pracovní adresář. `.env`, `.composer` a `.ssh` v adresáři volajícího jsou
v kontejneru překryté prázdným souborem / tmpfs, takže install ani build skripty balíčků
secrets projektu nepřečtou. Kontejner běží bez capabilities a s `no-new-privileges`.

`YARN_ENABLE_SCRIPTS` a `YARN_ENABLE_IMMUTABLE_INSTALLS` z prostředí volajícího jdou do
kontejneru jménem a mají přednost před `.yarnrc.yml` projektu - deploy jimi může vypnout install
skripty a vynutit instalaci přesně podle lockfilu.
Balíček, který skript opravdu potřebuje, se povolí v `package.json` projektu
(`"dependenciesMeta": {"<balíček>": {"built": true}}`), to platí i při vypnutých skriptech.

Token privátního registru nepatří do gitu: `.yarnrc.yml` projektu na něj odkazuje proměnnou
(`npmAuthToken: "${NPM_REGISTRY_TOKEN-}"`). `yarn` i `yarn3` předají do kontejneru každou proměnnou, na kterou
`.yarnrc.yml` odkazuje - z prostředí volajícího (CI) jménem, jinak z `.env` projektu přes dočasný soubor
`/tmp/adt-env.*`. Hodnota není na příkazové řádce a zbytek `.env` do kontejneru nejde.

Od 4.18 má Yarn přísnější výchozí hodnoty: `enableScripts: false` (balíčky při instalaci
nespouštějí skripty), `npmMinimalAgeGate: 1440` (neinstaluje verze mladší než den - ochrana
proti čerstvě kompromitovaným releasům) a `approvedGitRepositories: []` (žádné závislosti
z gitu). První `yarn install` projektu se starším lockfilem (`__metadata.version` 8) převede
lockfile na verzi 10 a do `.yarnrc.yml` sám dopíše staré chování (`enableScripts: true`,
`npmMinimalAgeGate: 0`, `approvedGitRepositories: ["**"]`); zároveň seřadí klíče a smaže
komentáře. Doporučení: ty tři řádky smazat a ponechat je jen tehdy, když bez nich projekt
nejde nainstalovat nebo sestavit (balíček opravdu potřebuje install skript nebo závislost
z gitu) - pak ideálně cíleně (`dependenciesMeta.<balíček>.built: true`, konkrétní repozitář).

### Yarn 6

`yarn6` je Yarn 6 ([yarnpkg/zpm](https://github.com/yarnpkg/zpm), přepis v Rustu), zatím release
candidate. Verze a sha256 binárek jsou v `lib/yarn6`. Binárka se při prvním spuštění stáhne
z GitHub release v kontejneru, ověří se proti součtu a uloží do `PROJECT_ROOT/.yarn/v6/bin`. Global
cache Yarnu 6 je v `.yarn/v6`, ne v `.yarn/cache`, protože cache Yarnu 4 má jiný formát. Kontejner,
mounty a proměnné jsou stejné jako u `yarn`.

Lockfile Yarnu 6 je JSON (`__metadata.version` 11) a Yarn 4 ho nepřečte. `yarn` proto projekt
s takovým lockfilem pustí rovnou přes `yarn6`, takže make, CI ani deploy (`dupd tool` čte stejný
`lib/yarn6`) se nemění. Projekt přejde na Yarn 6 jedním `yarn6 install`, který převede lockfile,
a `yarnPath` v `.yarnrc.yml` pak není potřeba.

Proč: Yarn 4 při plnění cache drží velké balíčky v paměti. Studený `yarn install` s `fontawesome-pro`
(384 MB) měl 3,5 GB anon a v build kontejneru deploye s limitem 4 GB ho zabil OOM. Yarn 6 tutéž
instalaci zvládne pod 1 GB a teplou za zlomek času.

Nefunguje se Yarnem 6: JS pluginy Yarnu 4, tedy i `@cyclonedx/yarn-plugin-cyclonedx` v `make sbom`
adt/make. Projekty s commitnutým SBOM (CRA) zatím zůstávají na Yarnu 4.

## sops

SOPS bez sítě, do kontejneru jdou jen `~/.ssh/id_ed25519` a `~/.ssh/id_rsa` (read-only). Klíč s heslem
v kontejneru (bez tty) neodemkne, dešifrování selže: odemčenou kopii předá `SOPS_AGE_SSH_PRIVATE_KEY_FILE`
(dělá ji `bin/sops-unlocked` z adt/make, heslo jednou na celý `make config` / `make secrets-decrypt`),
obálka pak připojí jen ten soubor. Pod sudo se proměnná ignoruje.

## de

`docker exec` do běžícího kontejneru projektu `${PROJECT_NAME}_<služba>`, přes něj jdou i `php`, `mysql`
a `mysqldump`:

```
de php bin/console cache:clear
```

Pracovní adresář v kontejneru je adresář volajícího přeložený přes bind mount kontejneru, pod kterým
leží (`<zdroj mountu>/releases/27` → `<cíl mountu>/releases/27`); mimo mounty `/var/www/html`.
Přebije ho `CONTAINER_PROJECT_ROOT` v `.env`. `.env` jde do kontejneru přes dočasný soubor
`/tmp/adt-env.*` (0600, po skončení příkazu se smaže), hodnoty tak nejsou vidět v argumentech procesu.

## dr

Jednorázový `docker run` nad předem postaveným image projektu `${PROJECT_NAME}_<image>`,
obdoba `de` pro nástroje, které nemají běžet trvale:

```
dr playwright test
```

Je stavěný tak, aby šel na hostu povolit v sudoers bez hesla (`sudo -E dr ...`, stejně jako `de`):
image nestaví ani nestahuje, běží pod UID volajícího, mountuje jen aktuální adresář (a jen když
leží v `PROJECT_ROOT`, který volající vlastní; do 3.26 celý `PROJECT_ROOT`) s překrytým `.env`,
`.composer` a `.ssh`, bez capabilities a s read-only rootfs. Prostředí jde do kontejneru jako u `de`
(`.env` a proměnné volajícího). Podrobnosti v `include/run`.

Proměnné z `.env` dostane kontejner přes `--env-file`, ale soubor `.env` v pracovním adresáři je
překrytý prázdným - kód, který by `.env` četl jako soubor, ho uvnitř nenajde.

`de`, `dr` i `composer` předávají `.env` s hodnotami jako `env_file` docker compose (od 4.0.1): uvozovky kolem
hodnoty, `export` a komentář za hodnotou bez uvozovek pryč, `"…"` s `\"` a `\\`, při opakování platí poslední
výskyt; `$VAR` se nerozvádí. Docker `--env-file` sám uvozovky nechává v hodnotě - `DSN='mysql:…'` dostala
konzole s uvozovkami, zatímco web přes compose bez nich.

Jméno image `${PROJECT_NAME}_<image>` odpovídá docker compose v1; compose v2 pojmenovává image
`<projekt>-<služba>`, takže s projekty na compose v2 `dr` image nenajde.

## Pod kým běží procesy v kontejnerech

Všechny obálky berou uživatele z `include/user`: pod sudo `SUDO_UID`/`SUDO_GID`/`SUDO_USER`
(sudo je nastaví vždy a volající je nepodstrčí ani s `-E`), bez sudo aktuální uživatel.
Proces v kontejneru tedy nikdy neběží pod nikým jiným než pod tím, kdo obálku zavolal.
`logname` se nepoužívá: bez tty (deployer, cron, CI) selže a po `su` vrací jiného uživatele.
`dr` a `composer` (s `PHP_IMAGE`) navíc odmítnou běžet jako root bez sudo.

Obálky, které pracují s kontejnery projektu podle `PROJECT_NAME` (`de`, `dr`, `redis-cli`,
`keydb-cli` a přes `de` i `php`, `mysql`, `mysqldump`), pod sudo vyžadují
`PROJECT_NAME` = `SUDO_USER` (`adt_require_own_project` v `include/env`; výjimka pro administrátory
ve skupině `sudo`, `wheel` nebo `admin`), takže účet projektu nesahá do cizích kontejnerů. `de` a `dr`
navíc ověří label `com.docker.compose.project` kontejneru / image (projekt `foo` by jinak přes službu
`bar_php` sáhl na `foo_bar_php` projektu `foo_bar`). Jména proměnných z `.env` musí být platná jména
shellu a proměnné, které obálky skládají do příkazu (`USE_TTY`, `NETWORK`, `envs`), se vždy nastavují
znovu - z prostředí volajícího (sudo SETENV) se nepřevezmou.
Hodnoty skládané do příkazu `docker` mají povolený jen bezpečný tvar (cesty bez mezer, `:`
a `,`) a jsou všude v uvozovkách. Obálky `age`, `ansible-vault`, `dredd` a `gulp` jsou od 3.20
odstraněné.
