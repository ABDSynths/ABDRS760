# Handoff — ABDRS760 (v0.1.0-alpha)

- **Status**: Implementación activa (`v0.1.0-alpha`) publicada en `https://github.com/ajabadia/ABDRS760.git`.
- **Árbol real**: `DspSources.cmake`, `dry/CMakeLists.txt` (`ABDRSynthTemplate.cmake`), `wasm/CMakeLists.txt` (`abdrs760_dsp.wasm`), `Source/Plugin/`, `WebUI/`, `Tests/S760DrySmoke.cpp`, `Tests/S760PluginAdapterTests.cpp` y `Tests/suiteCompliance.test.js`.
- **Bancos**: `workspace.requiredBanks` con las 4 librerías `local_only` registradas en `ABDFactoryBanks/factory_banks_catalog.json`.
- **Engine**: `ABDShared/Code/SynthEngines/RolandS7xx/` (`roland_s7xx_synth`, `ISoundEngine`).
- **Shared UI**: `ABDShared/Components/SynthEngines/RolandS7xx/RolandS7xxEnginePanel.js`.
