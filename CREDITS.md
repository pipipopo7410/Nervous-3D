# 素材來源與署名

**Z-Anatomy** by Gauthier Kervyn and Marcin Zielinski, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
Derived from **BodyParts3D**, © The Database Center for Life Science, licensed [CC BY-SA 2.1 Japan](https://creativecommons.org/licenses/by-sa/2.1/jp/).
The provided GLB conversions come from **ArianArsenal / Anatomy Explorer**: https://github.com/ArianArsenal/anatomy-explorer . Their README states that the converted model files are shared under CC BY-SA 4.0.

This demo recolors and selectively displays parts of the models. Appropriate attribution must remain visible on the public site, and share-alike obligations may apply to modified model assets.

### v1.6 additions
- eyes/tongue: organs.glb from ArianArsenal/anatomy-explorer / Z-Anatomy / BodyParts3D, CC BY-SA 4.0 (see upstream and attribution).
- outer ear auricle & cochlea: simple self-authored illustrative Three.js shapes, not an exact anatomical dataset.
- Reaction-time teaching range: scholarly studies commonly report ~0.2 s simple visual RT and slightly shorter auditory RT; this demo chooses 230/190 ms as representative figures and clearly labels these as estimates.

### v1.6.1
- Tongue visible dorsal region: original teaching geometry created using Z-Anatomy tongue bounds; the full original organ asset is retained, but not drawn.
- Primary auditory localization: GLB transverse temporal gyri / Heschl region, consistent with NCBI sources.

### v1.7
- Added teaching projections through named Z-Anatomy taste pathway meshes and salivary gland mesh. Original CC BY-SA 4.0 GLBs retained unchanged.


## Optional female exterior (separate, NOT part of original Z-Anatomy model)
Open Anatomy 3D by MervinR07, MIT code / CC BY 4.0 geometry; its female body is adapted from BodyParts3D, MakeHuman and HuBMAP.
https://github.com/MervinR07/open-anatomy-3d (attribution details in ATTRIBUTION.md and LICENSE-MODELS.md).
The browser retrieves anatomy-female.glb from jsDelivr only when external connectivity is available. It is NOT embedded in this ZIP or claimed to anatomically register with the preserved Z-Anatomy neural mesh. Users can switch to the unchanged original exterior.


## v3.2

恢復 Z-Anatomy 原始皮膚；不載入實驗性外來源女性外殼。股四頭肌末端運動支是明示為示意的路線，並非原始 GLB 的精細配準網格。
