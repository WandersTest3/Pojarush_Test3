# Pojarush data: supporter cards

This branch holds the data the Pojarush launcher reads from GitHub. It is not code: see
[`backend/README.md` on main](https://github.com/WandersTest3/Pojarush_Test3/blob/main/backend/README.md).

| File | What it holds |
|---|---|
| `config.json` | `api`: the address of the Pojarush backend (reports and supporter cards) |
| `donors.json` | The supporter cards shown on the loading screen, each from `start` to `end` (one month) |
| `grants.json` | Confirmed donations, by the SHA-256 of a launcher ID, waiting for or holding their card |
| `skins/` | The cards' skins |

Change it with `python3 tools/donors.py` from main.
