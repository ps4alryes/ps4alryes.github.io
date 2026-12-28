# ALRYES96 third-party exploit components

## PS4 14.04 - Slopkit Blackpool

The 14.04 exploit-chain files under `src/slopkit-blackpool/` are integrated from
[ArabPixel/WebKitty](https://github.com/ArabPixel/WebKitty), including the
Slopkit Blackpool implementation and its local module dependencies.
Credits: SaudiDos and Mansoor0x, with upstream integration by ArabPixel.

## PS4 14.05 - EXLPO host

The dedicated page under `14.05/` is adapted from
[X-F1REBALL-X/ps4-jb](https://github.com/X-F1REBALL-X/ps4-jb/tree/master/host/1405).
Credits: Mansoor0x (14.05 exploit), THE GAMING MASTER (host files), and
X-F1REBALL-X (host/UI integration). The GoldHEN v2.4b19.3 payload is reused
from the existing ALRYES96 payload directory; no duplicate GoldHEN binary is added.

These components are distributed under their upstream AGPL-3.0 terms. The
repository's root `LICENSE` file is retained. Use only on consoles you own.

## Known limitations

The upstream 14.04 Blackpool host documents a PS4 Pro memory-layout limitation:
Stage 1 may stop safely before the kernel stage on PS4 Pro. The 14.05 page
requires opening the dedicated page and pressing Start once while the console is online
to complete its cache; retry/refresh may be needed if the exploit attempt does not complete.