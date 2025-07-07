## Gem Ores

The mod currently adds **six unique gem ores**, distributed across the **Overworld**, **Nether**, and **End** dimensions. Each ore has four variants: **Stone**, **Deepslate**, **Netherrack**, and **Endstone**. While not all variants generate naturally, they are available for use, making it easier for datapacks or other mods to enable world generation compatibility.

Great, I’ll review the ore generation configuration in your `worldgen` classes to extract Y-level ranges, vein sizes, and spawn rates for each gem ore. I’ll update the wiki-style section accordingly with accurate data from your code.

I’ll let you know as soon as I’ve compiled the full generation details.


## Gem Ores

The mod currently adds **six unique gem ores**, distributed across the **Overworld**, **Nether**, and **End** dimensions. Each ore has four variants: **Stone**, **Deepslate**, **Netherrack**, and **Endstone**. While not all variants generate naturally, they are available for use, making it easier for datapacks or other mods to enable world generation compatibility.

Got it! Here's just the **"Naturally Generating Ores"** section with the updated Jaspilite entry, matching your original style:

---

### Naturally Generating Ores

The following gem ores generate naturally in specific dimensions, along with their typical Y-level distribution, vein sizes, and frequency:

* **Atherium** – Generates only in the End; it is the rarest and most powerful gem. It spawns from **Y -32** up to **Y 16** (most common around **Y -8**), forming veins of up to **5** ore blocks, with only about **one vein per chunk**.
* **Malachite** – Generates in the Overworld; a strong gem that is the second rarest overall. It occurs between **Y 0** and **Y 48** (peaking near **Y 24**), in clusters up to **10** ore, with roughly **two veins per chunk**.
* **Ruby** – Found in the Nether; a durable gem material that is the third rarest. It generates from **Y 20** to **Y 80** (most common around **Y 50**), with vein size up to **8** and around **three veins per chunk**.
* **Sunstone** – Found in the Overworld; a very rare gem (tied with Sapphire in rarity). It spawns from **Y 8** to **Y 40** (peak abundance at **Y 24**), forming veins up to **10** ore, with roughly **two veins per chunk**.
* **Sapphire** – Found in the Overworld; a very rare gem (tied with Sunstone in rarity). It generates from **Y 8** to **Y 40** (most abundant at **Y 24**), with veins up to **10** ore and about **two veins per chunk**.
* **Jaspilite** – Found in the Overworld; a mid-tier gem that is more common than Ancient Debris but rarer than Diamond. It spawns from **Y -16** to **Y 32** (most common around **Y 8**), forming veins of up to **10** ore blocks, with about **four veins per chunk**.

<img src="https://raw.githubusercontent.com/SucksAtstuff/Succs-Mod-Neoforge/master/docs/images/Ores.png" width="300">

---

## Dirty Gems

When any gem ore is mined, it drops a **Dirty Gem** (e.g., *Dirty Atherium*). These cannot be used in crafting recipes until they are cleaned. To clean them, players must use the **Gem Polishing Table**, which requires **water** and a dirty gem as input. The result is a **Clean Gem**, such as *Atherium*, which is used in all mod recipes.

---

## Gem Polishing Table

<img src="https://raw.githubusercontent.com/SucksAtstuff/Succs-Mod-Neoforge/master/docs/images/PolishingTableOrtho.png" width="300">

The **Gem Polishing Table** is a functional block used to convert **Dirty Gems** into their usable, cleaned form. Clean gems are essential for crafting with this mod.

### Functionality

* **Inputs**:

  * Accepts any **Dirty Gem** in its gem input slot (up to 64 items).
  * Accepts **Water** via buckets or fluid transport systems (from other mods).
* **Water Capacity**: Holds up to **64 buckets** of water.
* **Output**:

  * Processes the dirty gem into a **Clean Gem**, stored in a separate output slot (up to 64 items).
<div> <img src="https://raw.githubusercontent.com/SucksAtstuff/Succs-Mod-Neoforge/master/docs/images/PolishingSunstone.png" width="300"> <img src="https://raw.githubusercontent.com/SucksAtstuff/Succs-Mod-Neoforge/master/docs/images/DonePolishingSunstone.png" width="300"> </div>