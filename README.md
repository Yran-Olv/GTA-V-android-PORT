# 🇧🇷 PT-BR + Ajuste de Legendas + APK com Setas para Carro — GTA V Android Port

> **Testado na `v4.4.4 / v4.4.5-Release` (`com.playgta5.launcher`) — sem erro `DOWNLOAD STORY` e sem baixar os 15 GB de novo.**
>
> Este fork **não hospeda arquivos protegidos da Rockstar Games** (`.rpf`), pois os arquivos oficiais em português do Brasil (`portuguese.rpf` e `portuguese_REL.rpf`) **já vêm instalados** na pasta do jogo no seu celular.

## 🚗 APK Modificado — Direção por Setas (`<` / `>`) em Carros
Substitui o analógico esquerdo por **dois botões grandes `<` e `>`** apenas ao dirigir carros (com suporte a deslizar o polegar de um lado para o outro, compatível com **Native Controller**, **Keyboard** e **HUD Customizer**; a pé/avião/barco/paraquedas continuam com o analógico normal):
- 👉 **[Baixar `GTA_V_v4.4.5_SetasCarro.apk` (GitHub Release)](https://github.com/Yran-Olv/GTA-V-android-PORT/releases/tag/v4.4.5-car-arrows)**
- 📖 **[Detalhes técnicos do patch e guia de instalação segura](./mods/car-steering-arrows/README.md)**

---

## 🇧🇷 Ativar Menus, Legendas PT-BR e Corrigir Legenda Pequena / Tampada pelo FPS

### Por que antes dava erro (`DOWNLOAD STORY`) e como funciona agora?
- O motor do port fixa o idioma em inglês (`american.rpf`), mesmo com os 12 idiomas já presentes em `x64/data/lang/`.
- Trocar apenas `american.rpf` quebrava a validação porque o launcher (`StoryAssets`) e o leitor interno (`io.rs`) conferem o tamanho exato em bytes dentro de `manifest.json` (`bootset.json` não é usado no Android).
- Copiando `portuguese.rpf` → `american.rpf`, `portuguese_REL.rpf` → `american_REL.rpf` **e atualizando os 2 tamanhos no `manifest.json`**, todos os menus, HUD, missões e **legendas dos diálogos do Modo História** ficam em **PT-BR** (com acentos e `ç` nativos via `font_lib_efigs_pc`).
- Além disso, o contador `FPS` nativo do APK (`GameActivity.fpsText`, `12sp` + `8px` margin/padding) ocupa os **~5,8% inferiores** da tela e tampa a legenda padrão (`posY=".0051"`). Ajustar `HUD_SUBTITLE_TEXT` em `common/data/ui/frontend.xml` para **`posY="-0.085"`, `sizeX="1.40"`, `sizeY="0.234"`** (preservando exatos `26.194` bytes) sobe a legenda acima do FPS e a aumenta em **+40%**.

---

### ⚡ Método 1 — Automático (Scripts na pasta [`pt-br/`](./pt-br/))
Faz backup automático dos originais, ativa PT-BR, atualiza o `manifest.json` **e aplica o ajuste de altura/tamanho das legendas no `frontend.xml`**:

- **Windows (via USB / ADB):** baixe a pasta [`pt-br/`](./pt-br/), conecte o celular com **Depuração USB** ligada, feche a launcher e execute **`ativar_ptbr_windows_adb.bat`**.
- **Celular direto (Shizuku + `rish`):** rode `sh /caminho/para/ativar_ptbr.sh`.
- **Linux/macOS (ADB ou MTP):** `sh pt-br/ativar_ptbr.sh "/caminho/para/Android/data/com.playgta5.launcher"`.
- **Somente ajustar altura/tamanho da legenda acima do FPS:** use [`pt-br/ajustar_legenda_hud.sh`](./pt-br/ajustar_legenda_hud.sh).
- **Voltar para o inglês:** use [`pt-br/restaurar_ingles.sh`](./pt-br/restaurar_ingles.sh).

### 🛠️ Método 2 — Manual (via PC USB ou ZArchiver/MT Manager + Shizuku)
1. **Feche completamente** o GTA V Launcher (remova dos apps recentes).
2. Abra a pasta `Android/data/com.playgta5.launcher/files/game_data/data/x64/data/lang/`.
3. Faça backup (opcional) de `american.rpf`, `american_REL.rpf` e `data/manifest.json`.
4. Copie **`portuguese.rpf`** (`4.159.488` B) por cima de **`american.rpf`** e **`portuguese_REL.rpf`** (`4.003.840` B) por cima de **`american_REL.rpf`** (mantendo os originais `portuguese*.rpf` intactos).
5. Abra `Android/data/com.playgta5.launcher/files/game_data/data/manifest.json` e atualize os dois tamanhos:
   - **Antes:** `["x64/data/lang/american.rpf",4001792,1790644442],["x64/data/lang/american_REL.rpf",3856384,1790644442]`
   - **Depois:** `["x64/data/lang/american.rpf",4159488,1790644442],["x64/data/lang/american_REL.rpf",4003840,1790644442]`
6. Salve o `manifest.json`, abra o launcher e inicie o Modo História. Se as legendas estiverem desligadas, ative em **Pausa → Configurações → Tela → Legendas: Ligado**.

> **Observações:**
> - A interface do aplicativo **launcher** continua em inglês (os textos ficam compilados dentro do APK).
> - Apenas nomes isolados de veículos/itens de DLCs antigas (`americandlc.rpf`) continuam em inglês; menus, HUD, missões e legendas do Modo História ficam 100% em PT-BR.
> - O mesmo método funciona para outros idiomas latinos (`spanish`, `mexican`, `french`, `italian`, `german`, `polish`, `russian`) usando o tamanho exato em bytes do respectivo `.rpf` no `manifest.json`.

---

# GTA V Android — Native ARM64 Client & Launcher

[![Platform: Android](https://img.shields.io/badge/Platform-Android%208.0%2B-green.svg)](https://android.com)
[![Architecture: ARM64](https://img.shields.io/badge/Arch-arm64--v8a-blue.svg)](https://developer.android.com/ndk)
[![Donate: Buy Me A Coffee](https://img.shields.io/badge/Donate-Buy%20Me%20A%20Coffee-yellow.svg?logo=buy-me-a-coffee)](https://buy-me-coffee.wasmer.app/)

A native Android launcher and engine runtime for Grand Theft Auto V, engineered from the ground up for modern 64-bit ARM mobile devices with Vulkan hardware acceleration, console-grade controller support, and intelligent performance optimization.

---

## Discord Server

**[click to join](https://discord.gg/kjQnCN8tct)**

---

## 📲 Download & Installation

### Direct Download Link
👉 **[Download GTAV_Android](https://github.com/WALID1618Y/GTA-V-android-PORT/releases/tag/Grand-V)**

--

## 🎮 Key Features

* **High-Performance Native Architecture**: Custom native engine compiled natively for 64-bit `arm64-v8a` target architecture with optimized memory management.
* **Dynamic Resolution Scaling (DRS)**: Automated governor that continuously tracks device thermals and frametimes, dynamically adjusting render scaling between 65% and 85% to prevent thermal throttling and ensure fluid gameplay.
* **Complete Console Gamepad Integration**:
  * Plug-and-play Bluetooth & USB detection for **Sony DualShock 4**, **DualSense**, and **Xbox Wireless Controllers**.
  * Authentic GTA V console bindings for on-foot combat, vehicle handling, weapon wheels, and camera control.
  * Fine-tuned deadzones (`0.08f`) with exponential sensitivity curves for accurate analog aiming.
* **Zero-Touch HUD Auto-Hide**: On-screen touch buttons automatically fade away when a gamepad is connected for a pure console experience, and instantly restore if the controller disconnects or screen is touched.
* **Rolling Extraction Downloader**: Integrated background downloader service that safely verifies disk space and streams asset chunks efficiently.
* **Modern Android 14 Hardening**: Follows the principle of least privilege, using Android scoped storage (`getExternalFilesDir`) without requiring excessive storage permissions.

---

## ⚙️ System Requirements

| Requirement | Minimum (720p / Low Settings, 25–30 FPS) | Recommended (1080p / Medium Settings, 45–60 FPS) |
| :--- | :--- | :--- |
| **Operating System** | Android 10 (API 26) | Android 12 – 15 |
| **CPU Architecture** | 64-bit ARM64 (arm64-v8a), Octa-core | Snapdragon 8 Gen 2 / Gen 3 or Dimensity 9200+ |
| **GPU / Graphics** | Adreno 6xx / Mali-G99 | Adreno 7xx |
| **RAM** | 8 GB | 12 GB LPDDR5X |
| **Storage** | 15 GB | 15 GB |
| **Drivers** | Vulkan 1.3 | Vulkan 1.3 |
| **Cooling / Thermal** | Passive cooling (throttling expected) | Active cooling fan or phone cooler accessory |
| **Network** | 4G LTE | WIFI |

and also i recommend to play the game using controller for better experience.


---

## 🕹️ Gamepad Default Controls

| Action | Controller Button | In-Vehicle |
| :--- | :--- | :--- |
| **Move / Steer** | Left Analog Stick | Steering & Air Pitch |
| **Look / Camera** | Right Analog Stick | Camera Look |
| **Shoot / Gas** | R2 / Right Trigger | Accelerate / Drive |
| **Aim / Brake** | L2 / Left Trigger | Reverse / Brake |
| **Cover / Handbrake**| R1 / Right Bumper | Handbrake / Drift |
| **Weapon / Radio Wheel** | L1 / Left Bumper | Radio Station Selector |
| **Sprint / Confirm** | Button A (Cross ✕) | Handbrake Alternate |
| **Reload / Melee** | Button B (Circle ◯) | Cinematic Camera |
| **Jump / Climb** | Button X (Square ◻) | Duck in Car |
| **Enter / Exit Vehicle** | Button Y (Triangle △) | Bail Out / Exit Vehicle |
| **Horn / Crouch** | L3 (Left Stick Click) | Horn / Siren |
| **Look Behind** | R3 (Right Stick Click) | Rearview Camera |
| **Special Ability** | L3 + R3 (Both Sticks) | Franklin Driving Focus |
| **Pause / Settings** | START / Options | Pause / Settings |

---

## 🎮 Recommended GPU Drivers

### 🔹 Qualcomm Snapdragon (Adreno)
Download the driver ZIP and import it in **Settings → Enhancements → Select Custom Driver**:

* **Snapdragon 8 Gen 2 / 8+ Gen 1 (Adreno 730 / 740):** 
  👉 `Turnip Mesa v24.3.0 - Revision 19/20` (Best FPS & Vulkan 1.3 stability)
* **Snapdragon 865 / 870 / 888 (Adreno 650 / 660):** 
  👉 `Turnip Mesa v24.3.0 - Revision 18` (Fixes shader artifacts)
* **Snapdragon 845 / 855 / 778G (Adreno 630 / 640 / 642):** 
  👉 `Turnip Mesa v24.1.0 - Revision 18` (Low memory overhead)
* **Snapdragon 8 Gen 3 / 8 Elite (Adreno 750 / 830):** 
  👉 `Turnip Mesa v25.0.0-devel` or `Qualcomm v762.0`

### 🔹 MediaTek Dimensity (ARM Mali / Immortalis)
* **Do NOT install Turnip ZIPs** on MediaTek (they are only for Snapdragon Adreno).
* Keep your driver on **System Default Vulkan Driver**.
* The game automatically activates our native **Mali BCN Texture Transcoder** and **TBDR Tiler Mode** for maximum speed.

---

## ⚖️ Disclaimer
*This project is a non-commercial, experimental fan creation and educational research port. All Grand Theft Auto assets, trademarks, and intellectual properties remain the exclusive property of Rockstar Games and Take-Two Interactive.*
