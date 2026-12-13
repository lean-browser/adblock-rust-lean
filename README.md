# Cambios de Lean a adblock-rust

Lean Guard usa [adblock-rust](https://github.com/brave/adblock-rust) de Brave, versión 0.12.5 (commit `1977a85a59a8e210659207aa5997af9856bab34a`), bajo la licencia MPL 2.0.

Lean cambió dos archivos de esa librería, `src/resources/mod.rs` y `src/resources/resource_storage.rs`. Aquí están los dos como van en Lean, y `lean.patch` tiene la diferencia con el original. El resto de la librería va sin cambios.

Estos archivos siguen bajo MPL 2.0, ver [LICENSE](LICENSE).
