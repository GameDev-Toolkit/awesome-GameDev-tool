# Link audit

Every link in this list is expected to open for a human in a private window. This file records the ones that
**do not behave like a plain `200 OK`** — dead entries that were removed, sites that refuse automated clients,
links that flapped between runs, redirects that no longer land on the resource the entry promises, and plain
`http://` links.

Nothing in here is a to-do list by itself: a link is only removed when it is **certainly** dead. Everything else is
kept and documented, so the next maintainer knows the history and does not re-litigate the same link.

| | |
| :-- | :-- |
| Last full run | 2026-12-24T18:04:13Z — GitHub Actions, `scripts/check_links.py` |
| Links covered by that run | 1128 (README + CONTRIBUTING + CODE_OF_CONDUCT, minus `.linksignore`) |
| Links in `README.md` now | 1124 unique across 871 hosts |
| Result of that run | 1050 OK · 3 flagged broken (all false positives, see 3) · 74 blocked · 1 unverified · 1 ignored |
| Removed as dead | 3 |
| Alive, but refuses automated clients | 74 |
| Flapped between runs, alive | 9 |
| Redirect to another domain / brand | 47 |
| Plain `http://` links | 11 |


The run above finished a few minutes before the last edits to `README.md` (the Woovit and Free Texture Packer removals and the
InvokeAI URL), so any row for a link that no longer exists was dropped from the tables below. Everything listed is in the file today.

## How a link is judged

1. The weekly CI run checks every link with a real HTTP request from a GitHub runner (HEAD, then GET, retries, a serial re-check of failures).
2. Anything it flags is re-checked by hand from a different network and, where possible, with a second opinion
   (`isitdownrightnow`, a reader proxy, raw headers, the GitHub API, a web search for shutdown notices).
3. A link is deleted only when several independent sources agree it is gone. A site that merely blocks bots, times out,
   or answers `403` stays — a human browser reaches it.

## 1. Removed as dead

| Link | Entry | Where | Why it was removed | PR |
| :-- | :-- | :-- | :-- | :-- |
| `http://glslsandbox.com` | glsl-sandbox | 5.1 Shader Playgrounds and Editors | Server stopped answering. The CI runner got `connection refused`, an independent fetcher got HTTP 500 on both http and https, and the site had been reported down for over a week (`isitdownrightnow`: "DOWN for everyone"). The project was effectively killed by spam and abuse years ago. | #120 |
| `https://woovit.com` | Woovit | 16 Publishing, Stores and Marketing | The platform shut down on 20 December 2024 (announcement on its own X account). `woovit.com` no longer serves the product: it now 301s to an unrelated Vietnamese gambling-affiliate site, so there is no working destination left. | #121 |
| `https://free-tex-packer.com` | Free Texture Packer | 3.5 Sprite Sheets and Texture Atlases | The domain lapsed and was taken over: it no longer serves the tool and bounces through `survey-twist.com` to an unrelated travel site's `test` page (CI saw the first hop, a manual check saw the last one). The open-source project is still alive at `github.com/odrick/free-tex-packer` (1.3k stars, pushed 2026-11-24) if someone wants to re-add the entry with that URL. | this PR |

## 2. Alive, but refuses automated clients

These answer `403`, `429` or a challenge page. The server is up and the page opens in a browser; only robots are turned away.
They are kept and need no action — do not add them to `.linksignore` unless they start failing the weekly run.

| Link | Answer | README line |
| :-- | :-- | :-- |
| `http://libnoise.sourceforge.net` | HTTP 403 | 1007 |
| `https://8bitworkshop.com` | HTTP 403 | 874 |
| `https://academy.zenva.com` | HTTP 403 | 1496 |
| `https://api.arcade.academy` | HTTP 429 | 208 |
| `https://armorlab.org` | HTTP 403 | 395 |
| `https://artlist.io` | HTTP 403 | 750 |
| `https://atariage.com/forums/` | HTTP 403 | 907 |
| `https://boardgamegeek.com/forums/board/41/game-design` | HTTP 403 | 843 |
| `https://coolors.co` | HTTP 403 | 325 |
| `https://cppcheck.sourceforge.io` | HTTP 403 | 1217 |
| `https://developer.arm.com/Tools%20and%20Software/Arm%20Performance%20Studio` | HTTP 403 | 1201 |
| `https://free3d.com` | HTTP 403 | 692 |
| `https://globalgamejam.org` | HTTP 403 | 1562 |
| `https://irrlicht.sourceforge.io` | HTTP 403 | 179 |
| `https://leonardo.ai` | HTTP 403 | 931 |
| `https://metahuman.unrealengine.com` | HTTP 403 | 435 |
| `https://nsis.sourceforge.io` | HTTP 403 | 1288 |
| `https://phaser.io` | HTTP 403 | 64 |
| `https://pixabay.com/sound-effects/` | HTTP 403 | 616 |
| `https://poly.pizza` | HTTP 403 | 696 |
| `https://sdcc.sourceforge.net` | HTTP 403 | 887 |
| `https://sourceforge.net/projects/acme-crossass/` | HTTP 403 | 875 |
| `https://sox.sourceforge.net` | HTTP 403 | 661 |
| `https://steamdb.info` | HTTP 403 | 1089 |
| `https://store.epicgames.com` | HTTP 403 | 1135 |
| `https://vice-emu.sourceforge.io` | HTTP 403 | 903 |
| `https://wonderdynamics.com` | HTTP 403 | 1000 |
| `https://www.adobe.com/products/aftereffects.html` | HTTP 403 | 483 |
| `https://www.adobe.com/products/animate.html` | HTTP 403 | 284 |
| `https://www.adobe.com/products/illustrator.html` | HTTP 403 | 272 |
| `https://www.adobe.com/products/photoshop.html` | HTTP 403 | 257 |
| `https://www.adobe.com/products/premiere.html` | HTTP 403 | 748 |
| `https://www.adobe.com/products/substance3d-designer.html` | HTTP 403 | 408 |
| `https://www.adobe.com/products/substance3d-painter.html` | HTTP 403 | 409 |
| `https://www.adobe.com/products/substance3d-sampler.html` | HTTP 403 | 410 |
| `https://www.artstation.com` | HTTP 403 | 1530 |
| `https://www.autodesk.com/products/3ds-max/` | HTTP 403 | 378 |
| `https://www.autodesk.com/products/maya/` | HTTP 403 | 379 |
| `https://www.autohotkey.com` | HTTP 403 | 1606 |
| `https://www.blender.org` | HTTP 403 | 380 |
| `https://www.blenderkit.com` | HTTP 403 | 446 |
| `https://www.canva.com` | HTTP 403 | 1157 |
| `https://www.commanderx16.com` | HTTP 403 | 865 |
| `https://www.construct.net` | HTTP 403 | 101 |
| `https://www.coursera.org` | HTTP 403 | 1467 |
| `https://www.flaticon.com` | HTTP 403 | 716 |
| `https://www.fontsquirrel.com` | HTTP 403 | 364 |
| `https://www.gamedev.net` | HTTP 403 | 1531 |
| `https://www.gamedevmarket.net` | HTTP 403 | 679 |
| `https://www.gnu.org/software/emacs/` | HTTP 403 | 1306 |
| `https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler.html` | HTTP 403 | 1219 |
| `https://www.izotope.com/en/products/rx.html` | HTTP 429 | 646 |
| `https://www.midjourney.com` | HTTP 403 | 932 |
| `https://www.models-resource.com` | HTTP 403 | 699 |
| `https://www.nesdev.org/wiki/` | HTTP 403 | 910 |
| `https://www.newgrounds.com` | HTTP 403 | 1145 |
| `https://www.notebook.ai` | HTTP 403 | 783 |
| `https://www.realtimerendering.com` | HTTP 403 | 1488 |
| `https://www.reddit.com/r/GraphicsProgramming/` | HTTP 403 | 1537 |
| `https://www.reddit.com/r/IndieDev/` | HTTP 403 | 1538 |
| `https://www.reddit.com/r/Unity3D/` | HTTP 403 | 1541 |
| `https://www.reddit.com/r/gamedev/` | HTTP 403 | 1535 |
| `https://www.reddit.com/r/godot/` | HTTP 403 | 1536 |
| `https://www.reddit.com/r/pixelart/` | HTTP 403 | 1539 |
| `https://www.reddit.com/r/roguelikedev/` | HTTP 403 | 1540 |
| `https://www.reddit.com/r/unrealengine/` | HTTP 403 | 1542 |
| `https://www.scenario.com` | HTTP 429 | 939 |
| `https://www.shadertoy.com` | HTTP 403 | 478 |
| `https://www.tigsource.com` | HTTP 403 | 1543 |
| `https://www.turbosquid.com` | HTTP 403 | 701 |
| `https://www.unrealengine.com` | HTTP 403 | 63 |
| `https://www.vulkan.org` | HTTP 403 | 1411 |
| `https://www.w3.org/TR/webgpu/` | HTTP 403 | 1412 |
| `https://www.worldanvil.com` | HTTP 403 | 790 |

## 3. Flapped between runs, alive

Each of these failed at least one automated run and then opened normally on a manual check. Network flakiness, DNS
hiccups on the runner, and captcha walls that cut the connection are the usual causes. If one of them starts failing
every week, add it to `.linksignore` with the reason and the date.

| Link | What CI reported | Reality |
| :-- | :-- | :-- |
| `https://www.snipaste.com` | `Name or service not known` (DNS) | Opens normally; re-checked twice by hand. |
| `https://bibisco.com` | `RemoteDisconnected` | Answers `HTTP 202` with `SG-Captcha: challenge` — the host drops clients that do not solve it. |
| `https://www.popcornfx.com` | `RemoteDisconnected` | Same SiteGround captcha wall: `HTTP 202`, `SG-Captcha: challenge`. |
| `https://nandeck.com` | `RemoteDisconnected` | Opens normally; re-checked by hand. |
| `https://www.keymailer.co` | `No route to host` | Opens normally and redirects to `/creators/`. |
| `https://www.meshlab.net` | `Network is unreachable` | Answers `HTTP 200`. |
| `https://ambientcg.com` | timeout on re-check | Opens normally. |
| `https://gameprogrammingpatterns.com` | timeout on re-check | Opens normally. |
| `https://www.gnu.org/software/emacs/` | HTTP 403 / `Network is unreachable` | gnu.org blocks automated clients; the page renders through a reader proxy (Emacs 31.1). |

## 4. Redirects to another domain or brand

47 links still open, but through a redirect to a different domain. That is usually a rebrand, an
acquisition or a relocation of documentation. Nothing is broken — the row is here so a future editor does not mistake it
for a normal link. Pointing the entry straight at the new host is a cosmetic follow-up.

| Listed link | Lands on | README line |
| :-- | :-- | :-- |
| `https://affinity.serif.com/designer/` | `https://www.affinity.studio/graphic-design-software` | 273 |
| `https://affinity.serif.com/photo/` | `https://www.affinity.studio/photo-editing-software` | 258 |
| `https://armory3d.org` | `https://armory3d.com/` | 96 |
| `https://awesome.re` | `https://github.com/sindresorhus/awesome#readme` | 9 |
| `https://bevyengine.org` | `https://bevy.org/` | 97 |
| `https://blendermarket.com/products/auto-rig-pro` | `https://superhivemarket.com/products/auto-rig-pro` | 427 |
| `https://boardgamearena.com` | `https://en.boardgamearena.com/` | 842 |
| `https://buildbox.com` | `https://signup.buildbox.com/` | 98 |
| `https://cavalry.scenegroup.co` | `https://cavalry.studio/en/` | 752 |
| `https://desktop.github.com` | `https://github.com/apps/desktop` | 1242 |
| `https://developer.qualcomm.com/software/snapdragon-profiler` | `https://www.qualcomm.com/developer/software/snapdragon-profiler?redirect=qdn` | 1209 |
| `https://discord.com/developers/docs/developer-tools/game-sdk` | `https://docs.discord.com/developers/developer-tools/game-sdk` | 1068 |
| `https://docs-multiplayer.unity3d.com` | `https://docs.unity.com/en-us/engine/6000.7/manual/multiplayer` | 1033 |
| `https://docs.unity3d.com/Manual/Profiler.html` | `https://docs.unity.com/en-us/engine/6000.7/manual/analysis/profiler` | 1226 |
| `https://docs.unity3d.com/Manual/com.unity.timeline.html` | `https://docs.unity.com/en-us/engine/6000.7/manual/packages-list/packages-all/pack-core/com-unity-timeline` | 743 |
| `https://eigen.tuxfamily.org` | `https://libeigen.gitlab.io/` | 1385 |
| `https://gamedriver.io` | `https://gamedriver.ai/` | 1190 |
| `https://graphite.rs` | `https://graphite.art/` | 276 |
| `https://handmadehero.org` | `https://mollyrocket.com/#handmade` | 1481 |
| `https://hathora.dev` | `https://gamefabric.com/` | 1061 |
| `https://jqlang.github.io/jq/` | `https://jqlang.org/` | 1343 |
| `https://play.google.com/console` | `https://google.play/business/` | 1140 |
| `https://polycount.com` | `https://forums.polycount.com/` | 1534 |
| `https://readthedocs.org` | `https://about.readthedocs.com/?ref=app.readthedocs.org` | 1506 |
| `https://rivet.gg` | `https://rivet.dev/` | 1064 |
| `https://runwayml.com` | `https://runway.com/` | 997 |
| `https://textadventures.co.uk/quest` | `https://questviva.com/` | 158 |
| `https://unity.com/features/probuilder` | `https://docs.unity3d.com/Packages/com.unity.probuilder@6.0/manual/index.html` | 520 |
| `https://vginsights.com` | `https://app.sensortower.com:443/vgi/` | 1093 |
| `https://wayofthepixel.net` | `https://pixelation.org/` | 1546 |
| `https://windsurf.com` | `https://devin.ai/desktop` | 1315 |
| `https://wixtoolset.org` | `https://www.firegiant.com/wixtoolset/` | 1294 |
| `https://www.anthropic.com/claude-code` | `https://claude.com/product/claude-code` | 1322 |
| `https://www.appgamekit.com` | `https://darkbasic.com/home/appgamekit-studio/` | 95 |
| `https://www.criware.com/en/products/adx2.html` | `https://game.criware.com/criware-products#adx` | 624 |
| `https://www.dayofthedevs.com` | `https://www.dayofthedevs.org/` | 1158 |
| `https://www.flowscape.se` | `https://flowscapesolutions.com/` | 541 |
| `https://www.getpaint.net` | `https://paint.net/` | 265 |
| `https://www.minddesk.com` | `https://foxel.io/` | 418 |
| `https://www.movella.com` | `https://www.xsens.com/` | 441 |
| `https://www.notion.so` | `https://www.notion.com/` | 784 |
| `https://www.riffusion.com` | `https://www.flowmusic.app/` | 965 |
| `https://www.screentogif.com` | `https://nicke.tech/n-studio?migrated=true` | 1598 |
| `https://www.sketchup.com` | `https://sketchup.trimble.com/en` | 387 |
| `https://www.transifex.com` | `https://xtm.ai/transifex` | 1440 |
| `https://www.world-creator.com` | `https://www.bitethebytes.com/products/world-creator` | 533 |
| `https://www.xbox.com/en-US/developers` | `https://developer.microsoft.com/en-US/games/partner` | 1141 |

## 5. Still opens, but the product is gone or renamed

A `200` is not the whole story: these links resolve to a page that no longer describes the tool in the entry.

| Entry | Link | What happens now |
| :-- | :-- | :-- |
| Modo | `https://www.foundry.com/products/modo` | The link now opens Foundry's "we wind down Modo development" announcement instead of a product page. The tool is being discontinued. |
| Quixel Mixer | `https://quixel.com/mixer` | Redirects to the `quixel.com` root — the Mixer product page is gone. |
| Marmoset Toolbag | `https://marmoset.co/toolbag/` | Redirects to the `marmoset.co` root — the `/toolbag/` deep link no longer exists. |
| Charisma.ai | `https://charisma.ai` | Lands on `charismatic.studio`, an AI film/production studio. Same company name family, but the character-authoring tool this entry describes is not advertised anywhere on the new site — worth a manual look before the next refresh. |
| Tabnine | `https://www.tabnine.com` | Acquired by Tricentis on 30 July 2026. `tabnine.com` now 301s to a generic Tricentis product list; the product itself still lives, documentation is at `docs.tabnine.com`. |

## 6. Plain `http://` links

The contribution checklist asks for HTTPS. These are the links that still use plain HTTP, with the state of the HTTPS
variant where it was tested. They work as they are — switching them is a clean-up, not a fix.

| Link | README line | HTTPS variant |
| :-- | :-- | :-- |
| `http://colormind.io` | 324 | HTTPS works (200) |
| `http://enet.bespin.org` | 1026 | Host is UP; HTTPS not confirmed |
| `http://famitracker.com` | 580 | HTTPS works (200) |
| `http://libnoise.sourceforge.net` | 1007 | HTTPS answers 403 (Cloudflare challenge) — TLS is there |
| `http://libsound.io` | 627 | Host is UP; HTTPS not confirmed |
| `http://theweb.dk/KickAssembler/` | 882 | HTTPS works (200) |
| `http://www.drpetter.se/project_musagi.html` | 585 | HTTPS not tested — same host as sfxr, treat the pair together |
| `http://www.drpetter.se/project_sfxr.html` | 601 | HTTPS not tested |
| `http://www.graphicsmagick.org` | 341 | HTTPS **not** confirmed — keep plain HTTP (site itself is UP) |
| `http://www.makehumancommunity.org` | 433 | HTTPS works (200) |
| `http://www.wings3d.com` | 388 | HTTPS works (site redirects http → https) |

## 7. Looks broken, is not

Redirects that look alarming in a log but are artefacts of checking without a browser session:

- `https://sheets.google.com` — Redirects to a Google sign-in page for anonymous clients; fine in a browser.
- `https://github.com/GameDev-Toolkit/awesome-GameDev-tool/issues/new/choose` — Redirects to the GitHub login page when not signed in; fine in a browser.
- `https://apps.microsoft.com` — Adds `?hl=en-US&gl=US` — locale detection, harmless.

The remaining 75 redirects are cosmetic: a missing or extra `www.`, a trailing slash, a locale prefix
(`/en`, `/ja`), or a documentation page that moved inside the same site, plus 1 that only upgrade
`http` to `https`. They are not listed.

## 8. Unverified after re-check

- `https://www.meshlab.net` — connection error: [Errno 101] Network is unreachable (later opened normally; see section 3)

## 9. Re-running this audit

```bash
python3 scripts/check_links.py --jobs 32 --timeout 30 --retries 3 --recheck \
  --report link-report.md --json link-report.json
```

`.linksignore` already carries one permanent exception (`godotshaders.com`, whose WAF answers automated clients with a
non-standard `454`). Keep the reasons in that file short and dated, and mirror anything interesting into section 2 or 3 here.
