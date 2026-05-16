---

# Simple-Bash-Timer

Un timer minimale per Bash con notifiche audio.

## Installazione

```bash
curl -LO https://raw.githubusercontent.com/Dan69UwU/simple-bash-timer/main/timer
chmod +x timer
mv timer ~/.local/bin/

```

## Esempi d'uso

```bash
timer 30s
timer 10m
timer 1h 30m 10s
## ore minuti e secondi non devono essere necessariamente in ordine
```

## Note

* **Requisiti:** `paplay`.
* **Esci:** `Ctrl+C`.
