# Changelog — Please, Go There [DG Fork]

## [32.1] - 2026-11-27
### Corrigido
- **Auto-Updater SuperBLT:** Removidas as URLs mortas do `SimpleModUpdater` (`pd2mods.z77.fr`) e a vírgula sobrando em `mod.txt`, corrigindo a falha no Download Manager do SuperBLT e apontando para `dgmods-pd2/PleaseGoThere`.
- **Proteções Anti-Crash:**
  - `lua/civilianlogicsurrender.lua`: Adicionadas verificações defensivas para `FadingContour` e `data.unit:contour()` (evita crash caso *Fading Contour* não esteja ativo).
  - `lua/playerstandard.lua`: Adicionada verificação `gcw_get_my_custom_waypoint` (evita crash caso *GoonMod's Custom Waypoints* esteja ausente) e `or {}` em `managers.enemy:all_civilians()`.
  - `lua/huskplayermovement.lua`: Adicionadas verificações `alive(civilian_unit)`, `peer_by_unit(owner)` e `gcw_get_custom_waypoint_by_peer` para evitar crashes em co-op.
