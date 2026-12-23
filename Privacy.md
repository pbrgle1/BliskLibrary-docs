# Blisk Library: privacy

What Blisk Library stores on your computer, what it sends over the internet, and how to remove it all.

**In short:** Blisk has no account, no telemetry, no update check and no server of its own. Nothing goes to SittaDesign. Blisk sends data only when you use AI tagging, only to the service you chose, with your own key, and it asks before every run. If you let an AI agent of your own work with Blisk (experimental, off by default), what it reads goes to that agent's AI service. When you browse or download Poly Haven's assets, Blisk asks Poly Haven for its lists, pictures and files, and sends nothing about you or your assets. The Megascans place reads only files you already have: it uses no internet.

## What is sent, and where

Only these features use the internet, and only when you use them:

| Feature | Sent to | What is sent |
|---|---|---|
| AI tagging (online service) | The service you chose: Google (Gemini), Anthropic (Claude), OpenAI (ChatGPT) or fal.ai | Per asset: a small picture (at most 384 px; front and angled views side by side, or its thumbnail), its name, folder, pack or project name, type and size. Also the preset's instructions, your category list and the tag language. |
| AI tagging with a local model | The address you entered (by default your own PC) | The same as above, to your local server only. |
| Species names | GBIF, the public Global Biodiversity Information Facility (api.gbif.org) | Only a Latin name found in an asset's name or folder, such as "Betula pendula". On by default with online services; off with a local model until you switch it on. |
| Cost estimate, and the fal.ai model list | The public model list of OpenRouter (openrouter.ai) | Nothing about you or your assets: a plain request for the list of models and prices. Not used with a local model. |
| Model list | The service you chose (for fal.ai: OpenRouter's public list, see above) | Your key. Asked when the AI services settings open, when you click **Refresh** or save a key. |
| **Test** | The service you chose | Your key, one made-up asset line ("SM_Chair_Oak_01"), the preset's instructions and your category list. |
| Tag language other than English | The service you chose | The vocabulary words to translate, no asset data. |
| Poly Haven | Poly Haven (api.polyhaven.com, cdn.polyhaven.com, dl.polyhaven.org) | Requests for their list of assets (when you open a Poly Haven place, at most twice a day, or click **Check for New Assets**), the pictures of the tiles and previews you look at, an asset's list of files, and the files you download. Nothing about you or your assets. |

**AI agents** (experimental, off until you switch them on in a project): Blisk sends nothing over the internet for them. It answers an agent on this computer, through Unreal's own MCP server, which has no password. Other computers cannot reach that server, unless your project's Engine settings open Unreal's servers to the network (Blisk warns you then). The agent passes what it reads on to the AI service it uses, under your account there: names, folders, sizes, tags and pictures of the library assets it looks for, the names and places of objects in the open level, pictures of the level, and the paths of those pictures on your disk. **Switch On and Restart** also switches on Unreal's own tools for agents (the plugin EditorToolset). With them an agent can read and change more of the open project, for example its assets, materials and Blueprints, and read Unreal's log.

Not sent by Blisk: your own tags and descriptions, file paths on your disk, your user or computer name, the name of the project you have open. Blisk's requests identify themselves only as "Blisk (Unreal Engine plugin)"; to Poly Haven, as their terms ask, as "BliskLibrary/<version> (Unreal Engine plugin)". Like any internet request, the services see your IP address.

- **fal.ai** passes requests on to the model's maker (through OpenRouter), so your pictures and names reach fal.ai and the maker of the model you chose.
- **Gemini's free tier**: Google may use what you send to improve its products. With billing set up in Google AI Studio, it does not (see Google's terms).
- What each service keeps, and for how long, is set by that service's own terms.

Before every AI tagging run Blisk shows what will be sent where and the estimated cost, and waits for your OK. Other Blisk products can also start AI tagging of the assets they make, if you tick that there.

## Your API keys

Keys are stored in `%LOCALAPPDATA%\Blisk\AiKeys.json`, encrypted with Windows (DPAPI) for your Windows user: they cannot be read on another computer or by another user, and they are not in the Documents folder, which is often synced. The settings show only the last 6 characters. **Remove** deletes a key from this computer. Keys are not written to logs.

## What is stored on your computer

**`Documents\Blisk`** (your settings; synced if your Documents folder is synced):

- `Settings.json`: your library folders and projects (their paths), the projects that have used Blisk, and your Library Settings.
- `Categories.json`, `Collections.json` (with Favorites), `LibraryView.json` (tile size, sort, chips).
- `AiTagging.json`, `AiServices.json` (service, model, local address; shared with other Blisk products), `AiTranslations.json` (translated words), `AiPresets\` (your own presets).
- `PolyHaven.json`: your Poly Haven settings (quality, download folder, height maps).
- `Megascans.json`: your Megascans Library folders (their paths), and what you chose for single Megascans: category, shape and lighting of the picture, which picture shows, hidden or not.
- `ImportPresets.json`: your import presets and the preset each category uses.
- `ThumbnailLooks\`: the thumbnail settings you saved per lighting mode, and the names you gave the modes. `ThumbnailSkies\`: the sky pictures you added (copies, at most 2048 pixels wide).
- `Backups\`: your settings as they were before a **Restore**, one zip each time.

**`%LOCALAPPDATA%\Blisk`** (this computer only):

- `LibraryIndex.db`: the list of the assets in your library (names, types, sizes, file times).
- `Thumbnails\`: the pictures Blisk rendered.
- `Dependencies.json`, `SpeciesNames.json`: what assets use, and the names GBIF returned.
- `AiKeys.json`: your encrypted keys.
- `ProjectNames.json`: the folders of the projects you added and their names, so a project on a drive that is off still shows its assets.
- `Helper\`: working folders of the background helper, one per open Unreal Editor: its jobs and log (with asset paths), links to your library projects, and for libraries on network drives, copies of the files it works on (at most 20 GB per editor).
- `PolyHaven\`: Poly Haven's list of assets, the file lists and pictures Blisk fetched, and `Downloads\` (your Poly Haven downloads, unless you chose another folder).
- `Megascans\Fab\`: small information files (name, tags, size, material values) copied from Fab's download cache on this computer, because Fab deletes them after some days. `Megascans\Pictures\`: the pictures of Megascans surfaces and decals from your projects, rendered by Blisk or chosen by you. `Megascans\Look.json`: the lighting of those pictures.

**Your Poly Haven download folder** (if you chose another one): the files you downloaded, in `Poly Haven Materials`, `Poly Haven Meshes` and `Poly Haven HDRIs`. While a file downloads, its name ends with your computer's name and `.part`, so two computers sharing the folder never write the same file; on a shared folder, others can see that name until the download ends.

**Your Megascans Library folders**: beside a surface, in `<asset folder>\Blisk`, the picture Blisk rendered (`<id>.png`) and the one you chose yourself (`<id>_custom.png`). Blisk changes nothing else there.

**Inside each library project**, in its `Blisk` folder (on the network drive if the library is there, so shared with everyone who uses it):

- `tags.json`: tags, categories, colours, view and size choices, AI tags and descriptions, and which model and preset made them.
- `Thumbnails\`: your custom thumbnails, and the thumbnail settings you kept for single assets (`.look.json`).

**In a project you copy assets to** (**Copy to Project**, only when you click **Copy**): the asset files and the files they use, in its `Content` folder, and in its `Blisk` folder their tags and category (`tags.json`), custom thumbnails and thumbnail settings. Files that are there already are not overwritten.

**In the projects you work in:**

- A `Blisk` folder with the tags and custom thumbnails of the project's own assets (the project is listed as **This Project**), `PolyHaven.json` if you chose your own master material for Poly Haven, and `Megascans.json` if you chose a master material for Megascans surfaces.
- With AI agents switched on: `Saved\Blisk\Agent`, the pictures that agents asked for (the newest 60), and in the project's own folder the small set-up file for your agent, written when you click **Write Set-up File** (for example `.mcp.json`). The switch itself is in the project's user settings.
- `Saved\Blisk\LibraryShown.json`: the projects, folders and Poly Haven you hid from this project's Library.
- Imported assets, in `Content`, with the library's picture as their thumbnail. Poly Haven's in `Content/Blisk/PolyHaven`, and the materials Blisk makes for them in `Content/Blisk/Common`. Megascans in `Content/Blisk/Megascans`, or where Fab and Bridge put them (`Content/Fab`, `Content/Megascans`), with Fab's and Bridge's own materials (`Content/Fab`, `Content/MSPresets`); the project's Fab settings then point at Fab's.
- Once Blisk has kept builds: a marked block in the project's personal `Config\UserEngine.ini` that points Unreal at them (while **Use kept builds in my projects** is on).

**Kept builds**: Unreal's built data of the assets you imported (`Blisk_*.ddp` and `.json`, in a folder per Unreal version such as `UE5.8`), in `%LOCALAPPDATA%\Blisk\Builds` unless you chose another folder.

**Backups:** before the first change of a day, Blisk copies each settings and tags file to `<file>.bak-<date>` beside it and keeps the last three, so a damaged file can be restored. Your API keys are never copied this way.

## Removing everything

1. In **Library Settings > Speed and storage**, switch off **Use kept builds in my projects** and click **Remove Kept Builds**. If you chose another Poly Haven download folder, click **Remove** in **Library Settings > Poly Haven > More settings**. Then close Unreal.
2. Disable or uninstall the plugin (**Edit > Plugins**).
3. Delete `Documents\Blisk` and `%LOCALAPPDATA%\Blisk`, the `Blisk` folder inside each library project and each project you worked in, the folder of kept builds if you chose your own, and your own Poly Haven download folder if you chose one.
4. In each of your Megascans Library folders, delete the folders named `Blisk` beside the assets (search for `Blisk` in Explorer). They hold only pictures made or added in Blisk.

Assets you imported, or copied with **Copy to Project**, stay: they are ordinary files of those projects. Delete them in Unreal if you do not want them. A project that got copies also has a `Blisk` folder (step 3).

Delete `%LOCALAPPDATA%\Blisk\Helper` with Explorer while Unreal is closed: it can hold links into your library projects, and Explorer removes a link without touching what it points to.
