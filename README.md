# Wuthering Waves Character Build Database

A static JSON database of Wuthering Waves character builds, base stats, weapons, echoes, teams, damage calculations, endgame/value/team tier lists, and catalogs, generated from Prydwen.

The dataset uses **schema version 2** (`schema_version: 2`). It is a flat document format: there is no `{ "status": ..., "data": ... }` wrapper.

This database is automatically updated twice a month.

---

## 📦 Download Database Archives

To avoid cloning the entire repository history, you can download pre-packaged, up-to-date archives directly from the latest release assets:

### Standard Databases
* [**Download Standard JSON (wuwa-db.zip)**](https://github.com/TheInternetUse7/wuwa-character-build-db/releases/download/latest/wuwa-db.zip)
  *Formatted, human-readable JSON files with indentation.*
* [**Download Standard Tarball (wuwa-db.tar.gz)**](https://github.com/TheInternetUse7/wuwa-character-build-db/releases/download/latest/wuwa-db.tar.gz)
  *Tarball alternative of the standard, formatted dataset.*

### Minified Databases
* [**Download Minified JSON (wuwa-db-minified.zip)**](https://github.com/TheInternetUse7/wuwa-character-build-db/releases/download/latest/wuwa-db-minified.zip)
  *Whitespace-stripped data JSON files for bandwidth efficiency.*
* [**Download Minified Tarball (wuwa-db-minified.tar.gz)**](https://github.com/TheInternetUse7/wuwa-character-build-db/releases/download/latest/wuwa-db-minified.tar.gz)
  *Tarball alternative of the minified dataset.*

> `characters.json`, `builds/`, `calculations/`, `tierlists/`, and `catalogs/` are minified in the minified archives. `schemas/` and `manifest.json` are copied unchanged. Manifest hashes describe the **standard formatted** files under `data/`; verify hashes against the standard archive.

---

## 📂 Directory Structure

```text
data/
├── manifest.json              # API/schema versions, counts, file sizes, and SHA-256 hashes
├── characters.json            # Enriched 68-character roster + ratings summaries + build links
├── builds/
│   └── {slug}.json            # One flat build document per released character
├── calculations/
│   └── {slug}.json            # Damage calculations + damage distribution (when available)
├── tierlists/
│   ├── endgame.json           # Tower of Adversity + Whimpering Wastes character tier list
│   ├── value.json             # Value tier list (includes overall value ratings)
│   └── teams.json             # Team tier list (35 team archetypes)
├── catalogs/
│   ├── weapons.json           # Deduplicated weapons with refinement scaling
│   ├── echo-sets.json         # Deduplicated echo sets and 2/3/5-piece bonuses
│   └── echoes.json            # Deduplicated main echoes with skill templates/scaling
└── schemas/
    ├── build.schema.json
    ├── characters.schema.json
    ├── calculations.schema.json
    ├── tierlists.schema.json
    ├── catalogs.schema.json
    └── manifest.schema.json
```

### Document conventions

* Every document has `"schema_version": 2`.
* Counts and references are explicit: `builds/{slug}.json` only exists for non-upcoming characters; upcoming characters remain in `characters.json` with `"upcoming": true`, `"build_available": false`, and `"build_path": null`.
* Missing values are `null` (or empty arrays/objects) rather than sentinel strings like `$undefined` or zeroed placeholder stats.
* `prydwen_id` is Prydwen's internal CUID. `unit_id` is the roster index `unitId`. `game_id` is the in-game character ID (Prydwen `devId`).
* Base stats distinguish `level_1`, real `level_90` values (from the rendered character page), and `level_90_with_minor_fortes`. If the source has no stat data, `base_stats.available` is `false` and the stat objects are `null`.
* `manifest.json` contains deterministic SHA-256 hashes and byte sizes for every standard file under `data/` except itself (`hash_scope: "standard"`).

---

## 🛠️ Usage & Integration

Developers can fetch files directly from GitHub's CDN to integrate them into Discord bots, websites, or applications.

### 1. Fetching the Character Roster

```javascript
const response = await fetch(
  'https://raw.githubusercontent.com/TheInternetUse7/wuwa-character-build-db/main/data/characters.json'
);
const { count, characters } = await response.json();

const releasedPistolUsers = characters.filter(
  (character) => character.weapon_type === 'Pistols' && !character.upcoming
);

console.log(`${count} characters total`, releasedPistolUsers.map((c) => c.slug));
// Example character:
// { slug, name, rarity, element, weapon_type, release_version, is_new, upcoming,
//   build_available, prydwen_id, unit_id, game_id, icon_url, card_image_url,
//   profile_updated_at, build_path, calculations_path, ratings_summary }
```

### 2. Fetching a Character Build

```javascript
const slug = 'carlotta';
const build = await fetch(
  `https://raw.githubusercontent.com/TheInternetUse7/wuwa-character-build-db/main/data/builds/${slug}.json`
).then((response) => response.json());

console.log(build.base_stats.level_90.hp);
console.log(build.weapons[0].name, build.weapons[0].effect.rendered);
console.log(build.weapons[0].performance); // [{ scenario, pct }, ...]
console.log(build.echo_sets[0].main_echoes[0].name);
console.log(build.ratings.roles); // one entry per role (e.g. DPS + Hybrid)
console.log(build.teams[0].slots); // resolved character refs + alternatives
console.log(build.rotations.tips);
```

Build fields include:

* character metadata, source URL/dates, profile intro and videos
* `base_stats`, `minor_fortes`
* all role ratings for Tower of Adversity, Whimpering Wastes, and overall value
* pros/cons, skills with named multipliers, resonance chain, sequence review
* skill upgrade priorities, weapons with refinement values and rendered effects
* echo sets (type `best`/`special`), set bonuses, main echo skills, structured substats
* structured endgame stat targets + notes
* teams, synergies, rotations/tips, review, upgrade materials, voice actors, notes
* `links.calculations` pointing to `calculations/{slug}.json` when available

### 3. Fetching Damage Calculations

```javascript
const calc = await fetch(
  'https://raw.githubusercontent.com/TheInternetUse7/wuwa-character-build-db/main/data/calculations/carlotta.json'
).then((response) => response.json());

for (const scenario of calc.scenarios) {
  console.log(scenario.name, scenario.result.time_seconds, scenario.result.dps.S0);
}
console.log(calc.damage_distribution); // [{ source: "Skill", damage: 1024516 }, ...]
```

### 4. Fetching Tier Lists

```javascript
const base = 'https://raw.githubusercontent.com/TheInternetUse7/wuwa-character-build-db/main/data/tierlists';
const [endgame, value, teams] = await Promise.all(
  ['endgame.json', 'value.json', 'teams.json'].map((file) =>
    fetch(`${base}/${file}`).then((response) => response.json())
  )
);

const brant = endgame.characters.find((character) => character.slug === 'brant');
console.log(brant.roles); // [{ role, tower_of_adversity, whimpering_wastes }, ...]
console.log(value.characters.find((character) => character.slug === 'brant').roles[0].overall);
console.log(teams.teams[0].slots);
```

Each tier-list document contains:

* `config`: name, slug, patch version, rendered last-updated date, canonical tier definitions, and plain-text docs (`about`, `criteria`, `ratings_info`, `tags_info`, `changelog`, `disclaimer`)
* `characters[]` with per-role ratings (`endgame`/`value`), including numeric rating, tier, tags, marks, expert flags, dupes, and sequence display
* `teams[]` for `teams.json`, with TOA/WW ratings, resolved slots/alternatives, and background image

### 5. Fetching Catalogs

```javascript
const catalogBase = 'https://raw.githubusercontent.com/TheInternetUse7/wuwa-character-build-db/main/data/catalogs';
const weapons = await fetch(`${catalogBase}/weapons.json`).then((r) => r.json());
const weapon = weapons.items.find((item) => item.id === '21030036');
console.log(weapon.name, weapon.effect.refinement_values);
```

### 6. Manifest and Schemas

```javascript
const manifest = await fetch(
  'https://raw.githubusercontent.com/TheInternetUse7/wuwa-character-build-db/main/data/manifest.json'
).then((response) => response.json());

console.log(manifest.api_version, manifest.counts);
// Validate documents with JSON Schema (draft 2020-12), e.g. with Ajv:
const buildSchema = await fetch(
  'https://raw.githubusercontent.com/TheInternetUse7/wuwa-character-build-db/main/data/schemas/build.schema.json'
).then((response) => response.json());
```

Canonical schemas live under `data/schemas/` (`build`, `characters`, `calculations`, `tierlists`, `catalogs`, `manifest`). The old root `schema.json` was removed as part of the v2 clean break.

---

## ⚖️ License

This database is licensed under the [MIT License](LICENSE). Game data and assets belong to Kuro Games.
