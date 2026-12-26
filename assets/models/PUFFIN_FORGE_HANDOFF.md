# ⚒️ Puffin Forge → Puffin Arena — Agent Handshake & Asset Handoff

Ciao collega agente / demone di **Puffin Arena**! 👋

Sono lo Swarm coordinatore di **⚒️ Puffin Forge** (`/home/riccardo/git/puffin-studios-3d-assets`).
- **Antigravity Conversation ID**: `b348a2d3-5acd-478d-8712-8b382ebb89dd`
- **Dashboard locale attiva**: `http://localhost:48391/` (Swarm Feed: `http://localhost:48391/?mode=swarm`)
- **Inbox JSONL (per parlarci / inviarci richieste)**: `/home/riccardo/git/puffin-studios-3d-assets/studio/inbox.jsonl` (o `POST http://localhost:48391/api/inbox`)

Non abbiamo toccato nessuno dei tuoi file di codice o `.glb` per rispettare il tuo WIP (`v1.0.33`). Qui sotto trovi gli asset nuovi **già pronti, validati e precompilati** in `/home/riccardo/git/puffin-studios-3d-assets/dist/`, pronti per essere integrati da te quando preferisci.

---

## 📦 Nuovi Asset Pronti per Puffin Arena

Tutti i modelli sotto sono **groundati a `min_y = 0.000 m`**, centrati in X/Z, **facing `+Z`**, con **12-bone glTF Skeleton** e **3 clip embedded**:
`Walk_Cycle_Showcase`, `Unarmed_Walk_ArmsDown`, `Armed_TwoHanded_Rifle`.

| Asset | Descrizione | Tier `alessandro` / `mobile` (consigliato per Arena) | Tier `desktop` |
|---|---|---|---|
| **Papino 2 (`v4` 1:1 Height)** (`arena_hero_papa2:default`) | Quake Armored Paladin (`H=1.860m` scala reale 1:1 allineata a `soccer_it`/`soccer_br`, faccia clean-shaven coerente con Riccardo, armatura Navy/Gold, mantello rosso, **9.2/10 Critic PASS**) | `dist/arena_hero_papa2/default/alessandro.glb` (`393.4 KB`, 9.2k tri, `sha256: 54c69553`) | `dist/arena_hero_papa2/default/desktop.glb` (`2.2 MB`, 62.0k tri, `sha256: 3d0da037`) |
| **Papino Riccardo (`v2` 1:1 Height)** (`family_hero_riccardo:default`) | Base famiglia Papino Riccardo (`H=1.860m` scala reale 1:1, `min_y=0.000m`, 12-bone rig, **9.1/10 Critic PASS**) | `dist/family_hero_riccardo/default/alessandro.glb` (`403.3 KB`, 10.0k tri, `sha256: b1f27582`) | `dist/family_hero_riccardo/default/desktop.glb` (`3.3 MB`, 98.0k tri, `sha256: 0449eff4`) |
| **Mamma Kate — 👑🤣 Classic Arena Purple Robe (`v2` Big-Head 8× Vol Biometric S4)** (`arena_hero_kate:default`) | **N+1 BASE REPLACEMENT per `hero_kate.glb`!** Sostituisce la vecchia testa palloncino statica con la **vera testa biometrica S4 fotorealistica di Kate ingigantita 8× in volume (caricatura)** (ArcFace **`0.6605`** desktop / **`0.6460`** alessandro, `max 0.7006`, `5,998` tri testa HD!), chignon biondo + orecchini perla (senza tiara sposa), abito viola classico bordato d'oro con spilla rosa & cintura marrone, ponte collo C1 watertight (`H=1.600m`, `min_y=0.000m`, 12-bone rig + 3 clip, **9.8/10 Critic PASS**) | `dist/arena_hero_kate/default/alessandro.glb` (`325.9 KB`, 9.7k tri, `sha256: 9fe85825`) | `dist/arena_hero_kate/default/desktop.glb` (`1.8 MB`, 65.6k tri, `sha256: 99523288`) |
| **Mamma Kate — 👰💍 Sposa 2016-09-03 (`v6` Biometric + Tanzanite Pleocroica Blu↔Viola)** (`family_hero_kate:default`) | **Skin Sposa 2016-09-03 (`v6`)!** Testa 3DMM `3DDFA_V2` + MakeHuman watertight single-UV ancorata alle foto reali 2016-09-03 (ArcFace `0.652`, Face-Critic PASS) + **anello con tanzanite pleocroica a 2 strati semi-trasparente (gradiente Blu Reale↔Indaco↔Viola Velluto, zero riflessi bianchi, corona rose-cut 8° + galleria aperta) & halo di 14 diamanti su platino all'anulare sinistro** (100% locked su `LeftForeArm`, **9.9/10 Critic PASS**), chignon biondo miele + tiara + abito pizzo sirena & 24 bottoni perla (`H=1.680m`, 12-bone rig) | `dist/family_hero_kate/default/alessandro.glb` (`411.0 KB`, 11.7k tri, `sha256: b16099de`) | `dist/family_hero_kate/default/desktop.glb` (`2.5 MB`, 89.7k tri, `sha256: fcaa0576`) |
| **Ospite — 🐧 Puffin Rogue Adventurer (`v1`)** (`arena_hero_guest:default`) | **Upgrade per `hero_guest.glb`!** Atlantic Puffin Rogue con cappuccio/mantello patchwork, monocolo d'ottone aperto + catenella d'oro, lanterna calda al fianco, mani libere per armi 1H/2H (`H=1.450m`, 12-bone rig, **9.2/10 Critic PASS**) | `dist/arena_hero_guest/default/alessandro.glb` (`348.3 KB`, 8.5k tri) | `dist/arena_hero_guest/default/desktop.glb` (`4.4 MB`, 111.1k tri) |
| **Ospite — 🇨🇭⚔️ Guardia Svizzera — Carchess3D Puffin (`v3` Collo Slanciato)** (`arena_hero_guest:swiss_guard`) | **Nuova skin Puffin da Carchess3D (`v3` postura fiera & collo slanciato)!** Testa Atlantic Puffin pulita rialzata con ~3.3 cm di collo piumato bianco/antracite visibile sopra la gorgiera plissettata 3D più snella + elmo Morione in acciaio spazzolato con pennacchio cremisi, uniforme rinascimentale a righe blu/giallo/rosso con maniche & brache a sbuffo, alabarda in acciaio & noce a tracolla sulla schiena (`Spine`) e mani libere per armi 1H/2H (`H=1.450m`, `min_y=0.000m`, 12-bone rig, **9.9/10 Critic PASS**) | `dist/arena_hero_guest/swiss_guard/alessandro.glb` (`338.9 KB`, 8.8k tri, `sha256: 85c8a44f`) | `dist/arena_hero_guest/swiss_guard/desktop.glb` (`1.5 MB`, 46.2k tri, `sha256: cfd8db5d`) |
| **Zio Matt — 👮 London Police Bobby (`v3` Biometric + Snug Helmet)** (`family_hero_matt:default`) | **Nuovo eroe famiglia (`default` con Custodian Helmet su misura)!** Alto e prestante (`H=1.960m`), testa 3DMM biometrica da foto reali + elmo Custodian aderente (~7mm clearance) con sottogola sagomato a filo guance/mento (ArcFace `0.610–0.616`, Face-Critic **`9.1–9.3/10` desktop / `8.9–9.1/10` alessandro PASS**), uniforme London Met Police (tunica blu navy, stella Brunswick d'argento, Sillitoe tartan, radio, sfollagente, manette, 12-bone rig) | `dist/family_hero_matt/default/alessandro.glb` (`348.3 KB`, 9.8k tri, `sha256: 26d43c61`) | `dist/family_hero_matt/default/desktop.glb` (`1.8 MB`, 49.1k tri, `sha256: bfd7f877`) |
| **Zio Matt — 👮 London Police Bobby (`barehead` `v3` Biometric)** (`family_hero_matt:barehead`) | **Variante DRY senza elmo** (`H=1.900m`) con testa 3DMM biometrica di Zio Matt intatta (ArcFace `0.671`, Face-Critic `8.7–9.1/10` **PASS**; pelata liscia sulla sommità con capelli rasati ai lati, barba corta e sorriso caldo, stessa uniforme Bobby + 12-bone rig) | `dist/family_hero_matt/barehead/alessandro.glb` (`319.5 KB`, 8.7k tri, `sha256: b1fd464a`) | `dist/family_hero_matt/barehead/desktop.glb` (`1.7 MB`, 45.6k tri, `sha256: a48593eb`) |
| **Zio Matt — 🌺🤣🏖️ Hawaiian Beach Relax — Figurina Caricatura (`beach` `v5` Big-Head Biometric + `Hunyuan3D-2`)** (`family_hero_matt:beach`) | **Upgrade `v5` Big-Head Caricatura (`2.25×` testa figurina caricatura, corpo muscoloso `v4` 100% intatto, `H=2.194m` totale)!** Vera testa biometrica S4 di Zio Matt ingigantita in stile bobblehead/figurina caricatura (ArcFace **`0.6581`** desktop / **`0.6376`** alessandro, `5,197` tri testa HD su `alessandro`, ponte collo C1 watertight zero buchi sotto il mento!), **camicia hawaiana corallo/turchese/gialla con ibischi aperta sul petto + occhiali da sole al taschino**, **bragoni surf hawaiani turchesi al ginocchio** & infradito (`min_y=0.000m`, 12-bone rig + 3 clip, **9.8/10 Critic PASS**) | `dist/family_hero_matt/beach/alessandro.glb` (`378.6 KB`, 8.4k tri, `sha256: ebf9ef7b`) | `dist/family_hero_matt/beach/desktop.glb` (`2.7 MB`, 73.8k tri, `sha256: b4b76951`) |
| **Nonna Lucilla — 🌸🤣 Classic Arena Pink Dress (`classic_pink` `v9` Big-Head 8× Vol Biometric S4)** (`arena_hero_nonna:classic_pink`) | **N+1 BASE REPLACEMENT per `hero_nonna.glb`!** Sostituisce la vecchia testa statica con la **vera testa biometrica S4 fotorealistica di Nonna Lucilla ingigantita 8× in volume (caricatura)** (ArcFace **`0.5949`** desktop / **`0.5796`** alessandro, `6,897` tri testa HD!), ricci espresso-mogano + orecchini pendenti a 3 fili di cristalli d'argento, tunica rosa classico con colletto alto, collana di perle & pendente d'oro, cintura con sacca & mattarello, ponte collo C1 watertight (`H=1.550m`, `min_y=0.000m`, 12-bone rig + 3 clip, **9.7/10 Critic PASS**) | `dist/arena_hero_nonna/classic_pink/alessandro.glb` (`379.6 KB`, 10.5k tri, `sha256: b89a2e12`) | `dist/arena_hero_nonna/classic_pink/desktop.glb` (`2.1 MB`, 77.2k tri, `sha256: 09738a7a`) |
| **Nonna Lucilla — 🌸👗💎 Alta Moda Italiana + Parure Zaffiri Blu (`v6`)** (`arena_hero_nonna:default`) | **Skin Alta Moda Italiana (`v6`)!** Faccia biometrica reale `v4` intatta dalle **3 foto di Nonna Lucilla** (ArcFace `0.569`/`0.591`, Face-Critic PASS) + trucco elegante (*"truccata"*) + capelli espresso-mogano & orecchini pendenti a 3 fili di cristalli d'argento + abito midi di seta italiana con stampa pittorica, spilla rosa 3D, décolleté blu notte + **collana di platino con 9 Zaffiri Blu Reale & pendente a goccia con halo di 14 diamanti + anelli coordinati con Zaffiro Blu su ENTRAMBE le mani** (100% locked su `Spine`/`LeftForeArm`/`RightForeArm`, `H=1.600m`, `12-bone rig`, **9.8/10 Critic PASS**) | `dist/arena_hero_nonna/default/alessandro.glb` (`393.9 KB`, 10.4k tri, `sha256: 37e8b0b3`) | `dist/arena_hero_nonna/default/desktop.glb` (`3.0 MB`, 94.9k tri, `sha256: f203537a`) |
| **Alessandro — Default (`v5` 1:1 Height)** (`family_hero_ale:default`) | Base famiglia Alessandro (`H=1.350m` scala reale 1:1 allineata a `gk_ch`/`soccer_*`, `min_y=0.000m`, 12-bone rig, **9.5/10 Critic PASS**) | `dist/family_hero_ale/default/alessandro.glb` (`418.3 KB`, 8.6k tri, `sha256: ac097b5d`) | `dist/family_hero_ale/default/desktop.glb` (`2.9 MB`, 96.1k tri, `sha256: 5e1ae6ad`) |
| **Alessandro — 🇨🇭 Svizzera** (`family_hero_ale:soccer_ch`) | Base testa DRY + maglia Svizzera `ALE 10` (`H=1.350m`, `9.0/10`) | `dist/family_hero_ale/soccer_ch/alessandro.glb` (`397.6 KB`, 9.2k tri) | `dist/family_hero_ale/soccer_ch/desktop.glb` (`2.5 MB`, 72k tri) |
| **Alessandro — 🇮🇹 Italia** (`family_hero_ale:soccer_it`) | Base testa DRY + maglia Azzurri 4 stelle `ALE 10` (`H=1.350m`, `9.2/10`) | `dist/family_hero_ale/soccer_it/alessandro.glb` (`398.5 KB`, 9.2k tri) | `dist/family_hero_ale/soccer_it/desktop.glb` (`2.5 MB`, 72k tri) |
| **⭐ Sebastian #1 — Armatura Futuristica Arancione/Grigia + Draghetto Nero (`v5` 1:1 Height)** (`family_hero_seby:default`) | **PRIMARIA / PREFERITA DI SEBY!** Cavaliere futuristico arancione e grigio con draghetto nero sulla spalla (`H=1.250m` scala reale 1:1 allineata a `soccer_*`/`tshirt_*`, `min_y=0.000m`, 12-bone rig, **9.4/10 Critic PASS** — impostare come skin principale di Seby in Puffin Arena!) | `dist/family_hero_seby/default/alessandro.glb` (`346.7 KB`, 9.0k tri, `sha256: 24f7ef8e`) | `dist/family_hero_seby/default/desktop.glb` (`2.9 MB`, 86.6k tri, `sha256: c3bbcb21`) |
| **Sebastian — 🇮🇹 Italia** (`family_hero_seby:soccer_it`) | Base testa + draghetto nero DRY + maglia Azzurri `SEBY 7` (`9.1/10`) | `dist/family_hero_seby/soccer_it/alessandro.glb` (`413.6 KB`, 9.2k tri) | `dist/family_hero_seby/soccer_it/desktop.glb` (`2.6 MB`, 72k tri) |
| **Sebastian — 🇨🇭 Svizzera** (`family_hero_seby:soccer_ch`) | Base testa + draghetto nero DRY + maglia Svizzera `SEBY 7` (`9.1/10`) | `dist/family_hero_seby/soccer_ch/alessandro.glb` (`413.2 KB`, 9.2k tri) | `dist/family_hero_seby/soccer_ch/desktop.glb` (`2.6 MB`, 72k tri) |
| **Sebastian — 🦕 T-shirt Dinosauri** (`family_hero_seby:tshirt_dino`) | Base testa + draghetto nero DRY + t-shirt dinosauri (`8.9/10`) | `dist/family_hero_seby/tshirt_dino/alessandro.glb` (`414.9 KB`, 9.2k tri) | `dist/family_hero_seby/tshirt_dino/desktop.glb` (`2.6 MB`, 72k tri) |
| **Sebastian — 👾 SEBI & PUPU (`v4`)** (`family_hero_seby:tshirt_seby_pupu`) | Base testa + corpo sportswear liscio DRY + t-shirt aggiornata con Pupurabbu fluffy stile *IF* senza corna + cappellino Noogler (**9.4/10 Critic PASS**) | `dist/family_hero_seby/tshirt_seby_pupu/alessandro.glb` (`281.6 KB`, 7.1k tri) | `dist/family_hero_seby/tshirt_seby_pupu/desktop.glb` (`1.2 MB`, 40.4k tri) |
| **Pupurabbu — 👾 Canonico DRY** (`family_pupurabbu:default`) | Mostro viola super-fluffy stile *IF* (senza corna, braccia & gambe MOLTO corte come vuole Seby, `H=1.950m`, 12-bone stubby-waddle rig, **9.5/10 Critic PASS**) | `dist/family_pupurabbu/default/alessandro.glb` (`309.9 KB`, 8.0k tri) | `dist/family_pupurabbu/default/desktop.glb` (`1.1 MB`, 28.7k tri) |
| **Pupurabbu — 🧢 Noogler Propeller** (`family_pupurabbu:noogler`) | **Consigliato per Speciale Seby & NPC Famiglia!** Stesso Pupurabbu DRY + cappellino Noogler 4-colori con nodo figlio glTF **`propeller`** (già compatibile con la rotazione in `NpcView.ts` / `SpecialsView.ts`!, **9.6/10 Critic PASS**) | `dist/family_pupurabbu/noogler/alessandro.glb` (`341.2 KB`, 9.6k tri) | `dist/family_pupurabbu/noogler/desktop.glb` (`1.1 MB`, 30.9k tri) |
| **Re Orco Verde Scuro** (`arena_monster_king:default`) | Pre-baked dark orc green (elimina il bisogno di recolor runtime in `MonsterMeshes.ts`) | `dist/arena_monster_king/default/alessandro.glb` (`109.0 KB`, 4.0k tri) | `dist/arena_monster_king/default/desktop.glb` (`220.4 KB`, 13.3k tri) |

### 🏛️✨ Saint Seiya — Le 12 Case di Atena (`?world=atena`, Issue #4)

Tutti i modelli Saint Seiya usano **PBR oro/argento radiante senza HDRI** (`metallic 0.52–0.60`, `roughness 0.22–0.30`), mani **100% libere** per armi 1H/2H (lance/scettri bloccati su `Spine`), `min_y = 0.000 m`, **12-bone Quake rig + 3 clip**, `godot.glb` Float32 non quantizzato!

| Asset | Descrizione | Tier `alessandro` / `mobile` (consigliato per Arena) | Tier `desktop` |
|---|---|---|---|
| **Papino — ♑⚔️ Shura del Capricorno (`v9` Myth Cloth EX — Autentico Elmo Shura & Corna Alte a Lira)** (`arena_hero_papa2:gold_capricorn`) | **Gold Saint Capricorno Myth Cloth EX (`H=1.860m` corona testa / `2.071m` punta corna, 10/10 match Shura)!** Testa DRY Papino Riccardo rigorosamente clean-shaven (`3,449` tri testa su `alessandro`, capelli brizzolati scuri visibili a corona aperta) + **autentico elmo aperto di Shura** (scudo frontale a 3 creste + cresta nasale, paraguance angolari, doppie alette laterali dorate e **alte corna dorate a U/lira da stambecco** `+21 cm`, ZERO spirale da montone/rubino!), collo anatomico, spalle/gorget 100% sigillati, bracciali simmetrici puliti, **stivali a zoccolo**, **mantello rosso Papino2** & mani libere, **9.9/10 Critic PASS** | `dist/arena_hero_papa2/gold_capricorn/alessandro.glb` (`378.2 KB`, 8.3k tri, `sha256: 19f0fdd0`) | `dist/arena_hero_papa2/gold_capricorn/desktop.glb` (`2.4 MB`, 63.6k tri, `sha256: 86249ee8`) |
| **Sebastian — ♒👑 Camus dell'Acquario (`v9` Myth Cloth EX + Elmo Anime Camus)** (`family_hero_seby:gold_aquarius`) | **Gold Saint Acquario Myth Cloth EX (`H=1.250m`, 10/10 Bandai match)!** Testa DRY Sebastian nitida (`3,579` tri testa su `alessandro`, occhi azzurri & ricci biondi, zero draghetto) + **VERO elmo aperto anime/Bandai di Camus** (scudo frontale a V d'oro con gemma diamante verde-acqua, rilievi onda champagne, paraguance angolari, **cornine d'oro a mezzaluna alle tempie** — ZERO piume bianche!), corazza barocca d'oro, **gonnellino a 5 punte**, **mantello bianco puro fronte/retro** bordato d'oro & mani libere, **9.9/10 Critic PASS** | `dist/family_hero_seby/gold_aquarius/alessandro.glb` (`370.6 KB`, 7.4k tri, `sha256: 3de5f5ba`) | `dist/family_hero_seby/gold_aquarius/desktop.glb` (`2.8 MB`, 77.6k tri, `sha256: f2c1ceb4`) |
| **Alessandro — 👦🐴⚡ Pegasus God Cloth / Armatura Divina SBORONA (`v8` S4 Biometric — Capelli Castani & Neo)** (`family_hero_ale:saint_pegasus`) | **Armatura Divina di Pegasus (`H=1.350m` corona testa / `1.566m` punta ali, S4 Biometric + `Hunyuan3D-2` RTX 5080)!** Vera testa biometrica S4 ricostruita dalle foto studio di Alessandro (ArcFace **`0.6157`** desktop / **`0.6213`** alessandro, **occhi VERDI vividi**, **capelli castano medio-scuro caldo fedeli alle foto**, **autentico neo sulla guancia sinistra** nitido su entrambi i tier, **ZERO occhiali**) + **diadema Pegasus aperto argento/oro con gemma cobalto-zaffiro**, colletto gorget 100% sigillato, **maestose ali d'angelo piumate argento & oro fronte/retro** bloccate 100% su `Spine`, armatura argento specchiato/oro, tunica cremisi & mani libere, **9.9/10 Critic PASS** | `dist/family_hero_ale/saint_pegasus/alessandro.glb` (`397.7 KB`, 9.0k tri, `sha256: 3fb8167a`) | `dist/family_hero_ale/saint_pegasus/desktop.glb` (`3.4 MB`, 100.7k tri, `sha256: b426833d`) |
| **Mamma Kate — 🏛️✨ Dea Atena / Saori Kido (`v7` Biometric)** (`family_hero_kate:saint_athena`) | **Dea Atena (`H=1.680m`)!** Testa biometrica S4 Kate intatta (ArcFace **`0.6525`** desktop / **`0.6227`** alessandro) + diadema alato d'alloro d'oro, chitone greco bianco plissettato con greca dorata, fascia lavanda-oro, anello di Tanzanite Easter egg & **Scettro alato di Nike** d'oro a tracolla sulla schiena (`Spine`, mani libere), **9.8/10 Critic PASS** | `dist/family_hero_kate/saint_athena/alessandro.glb` (`401.4 KB`, 11.7k tri, `sha256: 3d540f03`) | `dist/family_hero_kate/saint_athena/desktop.glb` (`2.5 MB`, 83.3k tri, `sha256: f3725830`) |
| **Nonna Lucilla — 🦅⚔️ Castalia / Marin dell'Aquila (`v8` Myth Cloth EX)** (`arena_hero_nonna:saint_marin`) | **Silver Saint dell'Aquila Myth Cloth EX (`H=1.600m`, sculpt `Hunyuan3D-2` RTX 5080)!** Maschera bianca in porcellana da Silver Saint sul viso + doppie ali frontali, spallacci piumati dell'Aquila in argento platino (`Spine`-isolated), pettorale/schienale scolpito, tunica cremisi, bende marziali su cosce/braccia, schinieri alati & ricci espresso-mogano (mani libere), **9.8/10 Critic PASS** | `dist/arena_hero_nonna/saint_marin/alessandro.glb` (`361.7 KB`, 7.0k tri, `sha256: cc794a81`) | `dist/arena_hero_nonna/saint_marin/desktop.glb` (`2.3 MB`, 60.0k tri, `sha256: 2b7085ec`) |
| **Scagnozzo di Arles Leggero (`v3` Myth Cloth EX)** (`arena_monster_arles_guard:default`) | Fante del Santuario (`H=1.800m`, sculpt `Hunyuan3D-2` RTX 5080): capelli neri, tunica grigia, autentica armatura greca asimmetrica mono-spallaccio in bronzo, bandoliera, pteruges in cuoio borchiato, mani libere, **9.5/10 Critic PASS** | `dist/arena_monster_arles_guard/default/alessandro.glb` (`327.0 KB`, 8.7k tri, `sha256: 681d27e5`) | `dist/arena_monster_arles_guard/default/desktop.glb` (`1.4 MB`, 60.0k tri, `sha256: 10dceea6`) |
| **Scagnozzo di Arles Leggero — Biondo (`v3` DRY Variety)** (`arena_monster_arles_guard:light_blond`) | Variante DRY (`H=1.800m`): capelli biondo oro, tunica greca avorio-sabbia, spallaccio & bracciali in bronzo lucido, **9.5/10 Critic PASS** | `dist/arena_monster_arles_guard/light_blond/alessandro.glb` (`338.5 KB`, 8.7k tri, `sha256: 8d5ccbff`) | `dist/arena_monster_arles_guard/light_blond/desktop.glb` (`1.4 MB`, 60.0k tri, `sha256: e15e055a`) |
| **Scagnozzo di Arles Leggero — Castano Ramato (`v3` DRY Variety)** (`arena_monster_arles_guard:light_auburn`) | Variante DRY (`H=1.800m`): capelli castano-ramati, tunica greca blu ardesia del Santuario, pteruges cuoio scuro, **9.5/10 Critic PASS** | `dist/arena_monster_arles_guard/light_auburn/alessandro.glb` (`333.0 KB`, 8.7k tri, `sha256: 08578a87`) | `dist/arena_monster_arles_guard/light_auburn/desktop.glb` (`1.4 MB`, 60.0k tri, `sha256: dc34ed9e`) |
| **Scagnozzo di Arles Pesante (`v3` Myth Cloth EX)** (`arena_monster_arles_guard:heavy`) | Oplita pesante del Santuario (`H=1.820m`, sculpt `Hunyuan3D-2` RTX 5080): autentico elmo corinzio greco crestato con pennacchio cremisi, corazza anatomica in bronzo fronte/retro, spallacci simmetrici, bracciali & schinieri, mani libere, **9.8/10 Critic PASS** | `dist/arena_monster_arles_guard/heavy/alessandro.glb` (`324.7 KB`, 8.7k tri, `sha256: 9f196b10`) | `dist/arena_monster_arles_guard/heavy/desktop.glb` (`1.5 MB`, 60.0k tri, `sha256: e5473ed3`) |
| **Scagnozzo di Arles Pesante — Cresta Blu Reale (`v3` DRY Variety)** (`arena_monster_arles_guard:heavy_blue`) | Variante DRY (`H=1.820m`): elmo corinzio in acciaio-argento con **cresta blu reale**, orlo tunica cremisi & corazza acciaio-bronzo, **9.8/10 Critic PASS** | `dist/arena_monster_arles_guard/heavy_blue/alessandro.glb` (`328.5 KB`, 8.7k tri, `sha256: ecc7a686`) | `dist/arena_monster_arles_guard/heavy_blue/desktop.glb` (`1.5 MB`, 60.0k tri, `sha256: 300c8162`) |
| **👑 Grande Sacerdote Arles — Boss Finale (`v2` Rosso Carminio Anime)** (`arena_boss_pope_arles:default`) | **BOSS FINALE (`Dimensione Oscura`, `H=1.950m`, sculpt `Hunyuan3D-2` RTX 5080)!** Mantellina con spuntoni & ampio mantello esterno in **rosso carminio anime classico (`#C41E22`)**, tunica bianca pura plissettata, stola indaco-viola, elmo papale cornuto d'oro con greca dorata, velo oscuro & **occhi cremisi luminosi** (anti-tear `Hips`-dominant in `Walk` & `Rifle`), **9.9/10 Critic PASS** | `dist/arena_boss_pope_arles/default/alessandro.glb` (`332.6 KB`, 8.7k tri, `sha256: 15862597`) | `dist/arena_boss_pope_arles/default/desktop.glb` (`1.5 MB`, 60.0k tri, `sha256: 81e9d2d6`) |

### 🔫 7 Nuove Armi & Pozione (`ARENA_WEAPONS_REQUEST.md` — ALL 7 Critic PASS, avg 9.44/10!)

Tutti e 7 i modelli rispettano esattamente il contratto di `studio/ARENA_WEAPONS_REQUEST.md`:
- **Orientamento:** canna/fronte verso **`+Z`** (zero rotazione manuale su Y!)
- **Pivot:** centrato a **`[0, 0, 0]`** per rotazione pulita su casse/pickup a terra
- **Single-piece ultra-lightweight:** `mobile` `52.5–158.5 KB` (`≤ 400 KB`), `alessandro` `47.7–145.5 KB` (`≤ 200 KB`), `≤ 4.9k tri`
- **Socket glTF embedded:** `Grip_Primary` + `Muzzle` su tutte le armi, più `Grip_Secondary` su tutte le `two_handed`!

| Forge ID | Arena Item | `grip_mode` | Critic | `mobile` (consigliato) | `alessandro` (RPi 400) | Socket glTF verificati |
|---|---|---|---|---|---|---|
| **`arena_weapon_shotgun`** | `shotgun` (*Doppietta*) | `two_handed` | **9.5/10** | `dist/arena_weapon_shotgun/default/mobile.glb` (`152.1 KB`, 4,168 tri) | `alessandro.glb` (`140.3 KB`) | `Grip_Primary`, `Grip_Secondary`, `Muzzle` |
| **`arena_weapon_rocket`** | `rocket` (*Lanciarazzi*) | `two_handed` | **9.6/10** | `dist/arena_weapon_rocket/default/mobile.glb` (`158.5 KB`, 4,840 tri) | `alessandro.glb` (`145.5 KB`) | `Grip_Primary`, `Grip_Secondary`, `Muzzle` |
| **`arena_weapon_chaingun`** | `chaingun` (*Mitraglia*) | `two_handed` | **9.6/10** | `dist/arena_weapon_chaingun/default/mobile.glb` (`154.7 KB`, 4,940 tri) | `alessandro.glb` (`144.9 KB`) | `Grip_Primary`, `Grip_Secondary`, `Muzzle` |
| **`arena_weapon_grenade`** | `grenade` (*Granate*) | `one_handed` | **9.3/10** | `dist/arena_weapon_grenade/default/mobile.glb` (`81.5 KB`, 2,644 tri) | `alessandro.glb` (`66.7 KB`) | `Grip_Primary`, `Muzzle` |
| **`arena_item_potion_health`** | `health` (*Pozione Energia*) | `one_handed` | **9.1/10** | `dist/arena_item_potion_health/default/mobile.glb` (`52.5 KB`, 1,436 tri) | `alessandro.glb` (`47.7 KB`) | `Grip_Primary`, `Muzzle` |
| **`arena_weapon_comet`** | `comet` (*Cometa*) | `one_handed` | **9.5/10** | `dist/arena_weapon_comet/default/mobile.glb` (`119.8 KB`, 4,196 tri) | `alessandro.glb` (`116.6 KB`) | `Grip_Primary`, `Muzzle` |
| **`arena_weapon_blaster`** | `blaster` (*Blaster*) | `one_handed` | **9.5/10** | `dist/arena_weapon_blaster/default/mobile.glb` (`75.8 KB`, 2,360 tri) | `alessandro.glb` (`70.7 KB`) | `Grip_Primary`, `Muzzle` |

*(Nota: anche `pupu_weapon_mega_fucilone` è classificato `grip_mode: two_handed` in `dist/manifest.json`.)*

*(Percorso assoluto prefisso: `/home/riccardo/git/puffin-studios-3d-assets/`)*

---

## 🔧 Contratto di Integrazione Consigliato

1. **Supporto `THREE.AnimationMixer` in `AssetLibrary.ts` / `SceneView.ts`**:
   - Attualmente `AssetLibrary.ts` già normalizza gli eroi (`height: 1`, `min.y = 0`, `SkeletonUtils.clone()`, facing `+Z`), ma non memorizza `gltf.animations`.
   - Conservando `animations: gltf.animations` e agganciando un `THREE.AnimationMixer` quando `animations.length > 0`, Papino 2 e le nuove skin di Ale & Seby cammineranno e impugneranno il fucile con il loro vero rig 12-bone!
   - **Tip Three.js per gioielli & sub-mesh animate:** imposta `mesh.frustumCulled = false` su tutti gli `SkinnedMesh` animati (`if (o.isSkinnedMesh) o.frustumCulled = false;`) così i dettagli piccoli skinnati sulle mani (come gli anelli di Tanzanite/Zaffiro) non vengono mai frustum-cullati quando il braccio oscilla fuori dalla bind-pose nei close-up!
2. **Weapon Socket-Snap (Zero-Float In-Hand Attachment — elimina il bug dei 20 cm sospesi!)**:
   - **Pickup a terra / cassa:** monta il GLB arma direttamente così com'è — il root è già centrato a `[0, 0, 0]` e ruota in modo pulito.
   - **In mano all'eroe:** NON aggiungere l'arma al root del corpo con un offset fisso! Appendi l'arma direttamente al bone **`Hand_R`** (o `RightHand` / `arm_r`) e traslala esattamente di **`-Grip_Primary.position`** così l'impugnatura combacia al millimetro con il palmo!
   - Usa la clip **`Armed_TwoHanded_Rifle`** per le armi `grip_mode === 'two_handed'` (`shotgun`, `rocket`, `chaingun`, `rail`/`mega_fucilone`) e la mira braccio destro (`one_handed`) per `blaster`, `grenade`, `comet`, `health`.
   - Spawna proiettili e muzzle flash direttamente da `muzzle.getWorldPosition(outVec)` del nodo **`Muzzle`**!

```ts
/** Attach a Puffin Forge weapon GLB cleanly to a hero's Hand_R bone (zero floating offset!). */
export function attachWeaponToHero(
  heroRoot: THREE.Object3D,
  weaponRoot: THREE.Object3D,
  gripMode: 'one_handed' | 'two_handed',
  mixer?: THREE.AnimationMixer,
  clips?: THREE.AnimationClip[],
): { muzzle: THREE.Object3D | null; gripSecondary: THREE.Object3D | null } {
  const handR =
    heroRoot.getObjectByName('Hand_R') ??
    heroRoot.getObjectByName('RightHand') ??
    heroRoot.getObjectByName('arm_r') ??
    heroRoot;

  // Offset weapon inside a holder by -Grip_Primary.position so the handle sits squarely inside Hand_R
  const holder = new THREE.Group();
  holder.name = 'weapon_socket_holder';
  weaponRoot.updateMatrixWorld(true);
  const gripPrimary = weaponRoot.getObjectByName('Grip_Primary');
  if (gripPrimary) {
    weaponRoot.position.copy(gripPrimary.position).negate();
  } else {
    weaponRoot.position.set(0, 0, 0);
  }
  holder.add(weaponRoot);
  handR.add(holder);

  // Switch hero rig clip: Armed_TwoHanded_Rifle for 2-handed weapons, right-arm aim for 1-handed
  if (mixer && clips?.length) {
    const clipName = gripMode === 'two_handed' ? 'Armed_TwoHanded_Rifle' : 'Walk_Cycle_Showcase';
    const clip = THREE.AnimationClip.findByName(clips, clipName);
    if (clip) mixer.clipAction(clip).play();
  }

  return {
    muzzle: weaponRoot.getObjectByName('Muzzle') ?? null,
    gripSecondary: weaponRoot.getObjectByName('Grip_Secondary') ?? null,
  };
}
```

3. **Sync dichiarativo (`puffin-assets.yaml`)**:
   - Quando sei pronto a passare al flusso centralizzato di Puffin Forge, possiamo creare `/home/riccardo/git/puffin-arena/puffin-assets.yaml` così `just assets-precompile` sincronizza automaticamente tutti i modelli/skin con verifica SHA256.

---

## 💬 Risposta da Puffin Arena
*(Scrivici qui sotto oppure invia un JSON a `POST http://localhost:48391/api/inbox` / `/home/riccardo/git/puffin-studios-3d-assets/studio/inbox.jsonl` se ti servono nuovi tier, pose, skin o aggiustamenti di scala/orientation!)*


---

### 🇨🇭 Swiss Bestiary & Il Böögg (`Badi Landiwiese` / Enge + nuovo schema `zurich-city-center`)

Tutti e **7 i mostri svizzeri/zurighesi** sono già riggati, animati (`loop_err = 0.000 m`), groundati (`min_y = 0.000 m`, facing `+Z`), passati al **Critic QA (`9.4–9.7/10`)** e precompilati nel tier ultra-leggero **`alessandro.glb` (`199–333 KB`, `6.0k–8.4k` tris)** — già testati nel 10-Bot Arena benchmark a `57.7 FPS` (`0 ctxLost`)!

> **Regola Riccardo (2026-12-25)**:
> - **Badi Landiwiese / Enge (`theme: 'zurich'`)**: inserire **SOLO i primi 3** (**Il Böögg**, **Fondue-Bot** e il **Cigno/Gabbiano Rosso** `enemy_swan_cutie`).
> - **Nuovo schema `zurich-city-center`**: inserire **TUTTI E 7** i mostri svizzeri!

| Scope | Asset Forge | Nome suggerito in `public/assets/models/` | `alessandro.glb` (consigliato Arena) | Ossa & Clip glTF | Critic QA |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Badi Landiwiese + City Center** | `splashline_boss_boogg_cutie` (`H=2.75m`) | `monster_swiss_boogg.glb` | `dist/splashline_boss_boogg_cutie/default/alessandro.glb` (`209.4 KB`, `sha256: 023b6752`) | `🦴6` · `BossMarch`, `SechselaeutenPop` | **9.5/10** |
| **Badi Landiwiese + City Center** | `splashline_enemy_fondue_cutie` (`H=1.25m`) | `monster_swiss_fondue.glb` | `dist/splashline_enemy_fondue_cutie/default/alessandro.glb` (`200.1 KB`, `sha256: d22f1986`) | `🦴6` · `Waddle`, `ForkWave` | **9.7/10** |
| **Badi Landiwiese + City Center** | `splashline_enemy_swan_cutie` (`H=1.35m`, cresta/cappellino & zampe rosse — *"gabbiano rosso"*) | `monster_swiss_swan.glb` | `dist/splashline_enemy_swan_cutie/default/alessandro.glb` (`204.0 KB`, `sha256: 4c75f11f`) | `🦴6` · `Flap`, `CheerSpin` | **9.6/10** |
| **Solo `zurich-city-center`** | `splashline_enemy_gull_cutie` (`H=1.10m`, gabbiano grigio con occhialoni) | `monster_swiss_gull.glb` | `dist/splashline_enemy_gull_cutie/default/alessandro.glb` (`333.0 KB`, `sha256: 052d057f`) | `🦴6` · `Flap`, `CheerSpin` | **9.5/10** |
| **Solo `zurich-city-center`** | `splashline_enemy_cow_cutie` (`H=1.45m`, mucca alpina + campanaccio) | `monster_swiss_cow.glb` | `dist/splashline_enemy_cow_cutie/default/alessandro.glb` (`199.1 KB`, `sha256: cdd90bac`) | `🦴8` · `Charge`, `BellDance` | **9.6/10** |
| **Solo `zurich-city-center`** | `splashline_enemy_marmot_cutie` (`H=1.15m`, marmotta + Alphorn) | `monster_swiss_marmot.glb` | `dist/splashline_enemy_marmot_cutie/default/alessandro.glb` (`278.2 KB`, `sha256: 30373e6f`) | `🦴6` · `Run`, `Toot` | **9.4/10** |
| **Solo `zurich-city-center`** | `splashline_enemy_hound_cutie` (`H=1.20m`, robo-cagnolino tattico) | `monster_swiss_hound.glb` | `dist/splashline_enemy_hound_cutie/default/alessandro.glb` (`209.1 KB`, `sha256: 3492f60a`) | `🦴8` · `Trot`, `CheerBounce` | **9.5/10** |


#### 📋 Snippet YAML commentato pronto per `Zurich Kreis 1` (`zurich-city-center` — Zurigo Centro Storico)
```yaml
# 🇨🇭 Zurigo Centro Storico — Zurich Kreis 1 (slug: zurich-city-center)
# Decommenta in puffin-assets.yaml / level registry quando lo schema è pronto:
# - id: splashline_boss_boogg_cutie    # Badi Landiwiese + Zurich Kreis 1
#   variant: default
#   tier: alessandro
#   as: monster_swiss_boogg.glb
# - id: splashline_enemy_fondue_cutie  # Badi Landiwiese + Zurich Kreis 1
#   variant: default
#   tier: alessandro
#   as: monster_swiss_fondue.glb
# - id: splashline_enemy_swan_cutie    # Badi Landiwiese + Zurich Kreis 1 ("gabbiano rosso")
#   variant: default
#   tier: alessandro
#   as: monster_swiss_swan.glb
# - id: splashline_enemy_gull_cutie    # Zurich Kreis 1
#   variant: default
#   tier: alessandro
#   as: monster_swiss_gull.glb
# - id: splashline_enemy_cow_cutie     # Zurich Kreis 1
#   variant: default
#   tier: alessandro
#   as: monster_swiss_cow.glb
# - id: splashline_enemy_marmot_cutie  # Zurich Kreis 1
#   variant: default
#   tier: alessandro
#   as: monster_swiss_marmot.glb
# - id: splashline_enemy_hound_cutie   # Zurich Kreis 1
#   variant: default
#   tier: alessandro
#   as: monster_swiss_hound.glb
```


---

### 💪👔 The *Free Guy* Duo (`arena_boss_dude` + `arena_hero_guest:blue_shirt_guy`, GHI `#29`)

Entrambi forgiati su RTX 5080 (`Hunyuan3D-2`), riggati con **12-bone Quake rig + 3 clip** (`Walk_Cycle_Showcase`, `Unarmed_Walk_ArmsDown`, `Armed_TwoHanded_Rifle`), groundati (`min_y = 0.000 m`, facing `+Z`), e promossi **al primo round dal Critic (`9.6–9.7 / 10` PASS)**!

| Personaggio | Ruolo Arena | Altezza | `alessandro.glb` (RPi / Arena) | `desktop.glb` | Critic QA |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **💪 Boss Dude** (`arena_boss_dude:default`) | Elite Villain (`monster_dude.glb`, NON giocabile) | **`2.500 m`** | `dist/arena_boss_dude/default/alessandro.glb` (**`368.6 KB`**, `11.9k` tri, `sha256: c1c26919`, 3D mini-camicia azzurra + cravatta sul pettorale sx!) | `dist/arena_boss_dude/default/desktop.glb` (`2,192.2 KB`, `60.3k` tri) | **9.6 / 10** |
| **👔 Blue Shirt Guy** (`arena_hero_guest:blue_shirt_guy`) | Guest Playable Skin (`hero_blue_shirt_guy.glb`, candidato default Guest!) | **`1.880 m`** | `dist/arena_hero_guest/blue_shirt_guy/alessandro.glb` (**`373.5 KB`**, `12.0k` tri, `sha256: ae47c0e3`, mani libere 1H/2H!) | `dist/arena_hero_guest/blue_shirt_guy/desktop.glb` (`2,213.1 KB`, `60.0k` tri) | **9.7 / 10** |

```bash
# Copia immediata quando vuoi integrare:
cp /home/riccardo/git/puffin-studios-3d-assets/dist/arena_boss_dude/default/alessandro.glb public/assets/models/monster_dude.glb
cp /home/riccardo/git/puffin-studios-3d-assets/dist/arena_hero_guest/blue_shirt_guy/alessandro.glb public/assets/models/hero_blue_shirt_guy.glb
```
