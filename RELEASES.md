# Releases

Record of official releases for Dash2Dock Animated, aligned by GNOME Shell major version.

---

| Release | GNOME Target | Branch | Git Tag | Release Files | Date | Highlights |
|---|---|---|---|---|---|---|
| **v50.0** | GNOME 50 | `g50` | `v50.0` | [`dash2dock-lite-v50.0.zip`](dash2dock-lite-v50.0.zip)<br>`dash2dock-lite@icedman.github.com.zip` | 2026-10-07 | Major Milestone: Extensive updates -- hardened by AI. GNOME 50 baseline support, performance fixes, menu overhaul. |
| **v51.0** | GNOME 51 | `g51` | `v51.0` | [`dash2dock-lite-v51.0.zip`](dash2dock-lite-v51.0.zip)<br>`dash2dock-lite@icedman.github.com.zip` | 2026-12-23 | GNOME 51 support, off-stage Dash theme-node critical fix, locale-proof smoke check. |

---

## Release Details

### [v51.0] — 2026-12-23
* **Target GNOME:** 51
* **Branch:** `g51`
* **Tag:** `v51.0`
* **Artifacts:**
  - `dash2dock-lite-v51.0.zip` (GitHub Release asset)
  - `dash2dock-lite@icedman.github.com.zip` (EGO upload asset)

#### Features
* Added official support for GNOME Shell 51 (`shell-version` now covers 45–51; README updated).

#### Bug Fixes & Stability
* Avoided off-stage Dash preferred-size queries before the dock is attached to the stage, eliminating GNOME 51 `St-CRITICAL` (`st_widget_get_theme_node`) bursts on enable.

#### Changes & Internal
* Made the smoke-test state parser locale-independent (`LC_ALL=C` for `gnome-extensions info`).

---

### [v50.0] — 2026-10-07
* **Target GNOME:** 50
* **Branch:** `g50`
* **Tag:** `v50.0`
* **Artifacts:**
  - `dash2dock-lite-v50.0.zip` (GitHub Release asset)
  - `dash2dock-lite@icedman.github.com.zip` (EGO upload asset)

#### Milestone Note
> **Extensive updates — hardened by AI.** Comprehensive stabilization, leak elimination, lifecycle audit, and GNOME 50 compatibility.

#### Features
* First-class support for GNOME Shell 50.
* Dock item context menu upgrade & polish.
* Custom icons drag/click alignment fixes.

#### Bug Fixes & Stability
* Strict idle CPU budget enforcement (0% wakeups and clean pacing when idle).
* Animator lifecycle teardown cleanup & zero-leak probe compliance.
* Proper cleanup across enable/disable cycles.

#### Changes & Internal
* Cleaned packaging pipeline and automated release orchestration.
* Shipped release helper toolset (`tools/release.sh`, `tools/publish.sh`).
