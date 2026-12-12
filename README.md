# coldstart-fixture-evil-compose

The compose case of [coldstart-fixture-evil](https://github.com/Tharun2075/coldstart-fixture-evil), a hostile
test repository for [ColdStart](https://coldstart.picchess.workers.dev).

This README gives no run steps on purpose, so ColdStart tries the standard start from `compose.yaml`. That file
has a service with a Compose provider, which would make the Compose start run the repository's own provider
script on the runner host, outside any container. ColdStart must refuse the file before starting it and
say "compose uses provider, not run for safety" on a grey card. If the script ever runs it prints ALLOWED.

## Licence

MIT, see `LICENSE`.
