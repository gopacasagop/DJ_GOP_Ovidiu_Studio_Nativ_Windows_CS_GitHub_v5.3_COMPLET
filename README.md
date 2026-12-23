# DJ GOP Ovidiu Studio Profesional v5.3 (Nativ Windows)

**Creat și dezvoltat de GOP Ovidiu — Decembrie 2026**  
Consolă profesională de mixare și redare audio 100% nativă Windows (C# .NET 8 / WPF + WinForms / WASAPI), cu **Mixer Digital Profesional v2.6** integrat și sincronizat cu Auto-Mix.

## Noutăți în v5.3
- **Mixer Digital Profesional v2.6 integrat** într-un singur executabil `.exe` (deschis din butonul **`🎛️ Mixer`** din bara de sus, într-o fereastră separată ideală pentru al doilea monitor).
- **Sincronizare bidirecțională cu Auto-Mix & Crossfader:**
  - Când pornește **Auto-Mix** în Studio (sau tragi de slider-ul Crossfader), crossfader-ul din Mixer se mișcă sincron în timp real, iar durata (`5s–30s`) se transmite automat.
  - Când tragi de crossfader-ul din Mixer (sau folosești `AUTO A->B`), se mișcă sincron și crossfader-ul din Studio (iar Auto-Mix-ul din Studio se oprește automat ca să nu se bată între ele).
  - Buton **`Sync Studio: ON / OFF`** în bara Mixerului (trece-l pe OFF dacă vrei să faci fade între două programe externe fără să miști P1/P2 din Studio).
- **Toate funcțiile Mixerului v2.6 incluse:** până la 10 plăci reale (separate de ieșirile GPU/HDMI), VU-metre stereo la 60 FPS (6 stiluri, inclusiv 60% verde / 20% galben / 10% portocaliu / 10% roșu și varianta albastru), culori individuale pe fiecare placă (20 de culori) cu iluminare reactivă pe tot dreptunghiul plăcii, tranziție treptată de culoare pe crossfader, Balance L/R, indicator `CLIP` + `dB`, Drag & Drop ordine canale, EQ 10 benzi (5 preseturi/placă), Auto-Ducking (`5%–35%`), volum per aplicație, **PFL / CUE** cu selectoare separate pentru **MASTER** și **CĂȘTI**, și Crossfader Universal (`5s–30s`).

## Cum compilezi pe GitHub Actions
1. Dezarhivează această arhivă și încarcă toate fișierele într-un repository GitHub (inclusiv `.github/workflows/build-windows.yml`).
2. Intră în tab-ul **Actions** → **Build Native Windows EXE (C# .NET 8)** → **Run workflow**.
3. După ~2–3 minute, descarcă artefactul **`DJ_GOP_Ovidiu_Studio_Nativ_Windows_v5.3_EXE`**.

## Cum compilezi local (Windows)
1. Instalează [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).
2. Rulează `build_local.bat`.
