# Guida configurazione Unity 6 per PICO 4 Ultra e PICO Neo 3

Configurazione testata su **Unity `6000.0.85f2`** per generare una build Android compatibile sia con **PICO 4 Ultra** sia con **PICO Neo 3** (testato con PICO OS `5.9.9.0`).

---

## 1. Pacchetti da usare (con link)

| Pacchetto | Versione / URL | Link / Installazione |
| --- | --- | --- |
| **PICO OpenXR Plugin** (`com.unity.xr.openxr.picoxr`) | `1.4.1` (Git URL) | https://github.com/Pico-Developer/PICO-Unity-OpenXR-SDK.git *(Package Manager → `+` → Add package from git URL)* |
| **OpenXR Plugin** (`com.unity.xr.openxr`) | `1.15.1` *(consigliata, evitare `1.16.x` con PICO OpenXR 1.4.1)* | [Documentazione Unity OpenXR](https://docs.unity3d.com/Packages/com.unity.xr.openxr@1.15/manual/index.html) |
| **XR Plug-in Management** (`com.unity.xr.management`) | `4.7.0` | [Documentazione XR Plug-in Management](https://docs.unity3d.com/Packages/com.unity.xr.management@4.7/manual/index.html) |
| **XR Interaction Toolkit** (`com.unity.xr.interaction.toolkit`) | `3.0.11` | [Documentazione XR Interaction Toolkit](https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@3.0/manual/index.html) |
| **Android Logcat** (`com.unity.mobile.android-logcat`) *(consigliato per debug)* | `1.4.7` | [Documentazione Android Logcat](https://docs.unity3d.com/Packages/com.unity.mobile.android-logcat@1.4/manual/index.html) |

Estratto consigliato per `Packages/manifest.json`:

```json
"com.unity.mobile.android-logcat": "1.4.7",
"com.unity.xr.interaction.toolkit": "3.0.11",
"com.unity.xr.management": "4.7.0",
"com.unity.xr.openxr": "1.15.1",
"com.unity.xr.openxr.picoxr": "https://github.com/Pico-Developer/PICO-Unity-OpenXR-SDK.git"
```

> **Importante:** NON installare contemporaneamente `PICO Unity Integration SDK` (`com.unity.xr.picoxr`) e `PICO Unity OpenXR SDK` (`com.unity.xr.openxr.picoxr`). Per la compatibilità con **PICO Neo 3 (`5.9.9.0`) + PICO 4 Ultra** su Unity 6 usare solo **`PICO-Unity-OpenXR-SDK`** (`com.unity.xr.openxr.picoxr`).

---

## 2. Configurazione del progetto Unity

### Player Settings (`Edit → Project Settings → Player → Android → Other Settings`)
- **Application Entry Point**: **`Activity`** *(disabilitare `GameActivity`)*
- **Minimum API Level**: `Android 10.0 (API 29)`
- **Target API Level**: `API 32` *(o `API 34`; evitare `Automatic / 36`)*
- **Scripting Backend**: `IL2CPP`
- **Target Architectures**: solo `ARM64`
- **Color Space**: `Linear`
- **Graphics APIs**: `Vulkan`

### XR Plug-in Management (`Edit → Project Settings → XR Plug-in Management → Android`)
- Abilitare **solo `OpenXR`** come Plug-in Provider.
- Sotto **`OpenXR → Android`**:
  - **Render Mode**: `Single Pass Instanced` (o `Multi-pass` per test di stabilità).
  - **OpenXR Feature Groups**: abilitare **`PICO Support`** / **`PICO XR Support`** e **`PICO OpenXR Features`**.
  - **Interaction Profiles**: abilitare i profili dei controller usati (**PICO Neo3**, **PICO 4**, **PICO 4 Ultra**).
  - **Evitare feature MR non necessarie su progetti VR puri** (lasciare disabilitate `Spatial Anchor`, `Scene Capture`, `Spatial Mesh`, `Passthrough`, `Body Tracking` se non usate, per evitare permessi/metadati MR inutili sul PICO Neo 3).
- Aprire **`Project Validation`** (sotto XR Plug-in Management) e cliccare **`Fix All`** per eventuali errori/avvisi.

---

## 3. Riepilogo dei problemi incontrati e risoluzioni

1. **Crash immediato dopo la rotella di caricamento (`SIGABRT` in `Pxr_InitPsensor`)**
   - **Errore logcat**: `JNI DETECTED ERROR IN APPLICATION: java_class == null in call to GetStaticMethodID` dentro `libpxr_api.so (Pxr_InitPsensor)` chiamato da `libgame.so`.
   - **Causa**: `PICO Unity Integration SDK 2.5.0` (obsoleto per Unity 6 e PICO 4 Ultra) combinato con `Application Entry Point = GameActivity` (`UnityPlayerGameActivity`).
   - **Soluzione**: passaggio a `Application Entry Point = Activity`, `Target API Level = 32` e rimozione dell'SDK 2.5.0.

2. **Blocco sulla rotella di caricamento su PICO Neo 3 con musica di sottofondo attiva (`XR_ERROR_RUNTIME_UNAVAILABLE`)**
   - **Errore logcat**: `xrEnumerateInstanceExtensionProperties / xrCreateInstance: XR_ERROR_RUNTIME_UNAVAILABLE` e `dlopen failed: library "libruntime.pxr.so" not found` / `Null cursor when querying system content resolver`.
   - **Causa**:
     - Con **PICO Unity Integration SDK 3.4.0** (`com.unity.xr.picoxr`), il pacchetto forza `LoaderForUnitySDK_1_1_0.aar` che funziona su PICO 4 Ultra ma sul PICO Neo 3 (`5.9.9.0`) fallisce nel caricare il runtime OpenXR.
     - Anche forzando il loader Khronos generico di Unity (`openxr_loader.aar`), il broker di sistema su questo firmware del PICO Neo 3 restituisce `Null cursor` e il fallback cerca `libruntime.pxr.so` (non presente in `/system/priv-app/XRRuntime/XRRuntime.apk`).
   - **Soluzione**: sostituzione di `PICO Unity Integration SDK` con **`PICO Unity OpenXR SDK`** (`com.unity.xr.openxr.picoxr` v`1.4.1`, che include `libopenxr_pico.so` e il proprio `libopenxr_loader.so`), mantenendo **`com.unity.xr.openxr` `1.15.1`**.

3. **Aggiornamento OpenXR a `1.16.x`**
   - **Nota**: consigliato restare su **`com.unity.xr.openxr` `1.15.1`**, poiché `com.unity.xr.openxr.picoxr` `1.4.1` usa il meccanismo classico di custom loader (`libopenxr_loader.so` senza `CustomRuntimeLoaderName`), mentre dalla `1.16.0` Unity ha modificato la gestione dei custom loader.

---

## 4. Firmware e debug rapido con ADB

- **PICO Neo 3 OS `5.9.9.0`**: già adeguato, non serve aggiornare l'OS.
- **Leggere i crash dal visore collegato via USB** (con Debug USB attivo):
  ```powershell
  adb logcat -b crash -d
  ```
- **Leggere i log Unity e OpenXR**:
  ```powershell
  adb logcat -d -s Unity:V OpenXR-Loader:V OpenXR:V XR:V AndroidRuntime:E DEBUG:I
  ```
  *(In alternativa, direttamente in Unity: **Window → Analysis → Android Logcat**.)*
