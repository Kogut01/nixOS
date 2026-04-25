<div align="center">

# `nixOS`

Modularnie, czytelnie i gotowe do codziennej pracy.

[![NixOS](https://img.shields.io/badge/NixOS-supported-5277C3?style=flat-square&logo=nixos&logoColor=white&labelColor=bla)](#-linux)
[![License MIT](https://img.shields.io/badge/license-MIT-5277C3?style=flat-square&logo=nixos&logoColor=white&labelColor=2C3E66)](../LICENSE)

</div>

<br>

## O projekcie

Modularna konfiguracja NixOS oparta o flakes i Home Manager.
Repozytorium jest podzielone na hosty, moduły oraz konfiguracje użytkownika, co ułatwia rozwijanie i utrzymanie systemu.

## Co zawiera

- Hosty: `desktop`, `server`
- Moduły systemowe: audio, ustawienia Nix, sprzęt (NVIDIA)
- Moduły desktop: Hyprland, greetd, fonty, gaming
- Moduły home-manager: motyw i zsh

## Szybki start

```bash
# podgląd wyjść flake
nix flake show

# aktywacja konfiguracji desktop
sudo nixos-rebuild switch --flake .#desktop
```

## Struktura

- `hosts/` - definicje hostów
- `modules/` - moduły systemowe, desktopowe i home-manager
- `users/` - profile użytkowników

<br>

---

<div align="center">

### 📜 Licencja 📜

Projekt jest udostępniany na licencji [MIT](../LICENSE).

Copyright © 2026 [Kogut01](https://github.com/Kogut01)

</div>