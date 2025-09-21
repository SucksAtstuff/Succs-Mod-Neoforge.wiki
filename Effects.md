## Status Effects

### **True Fire**

* **Category:** Harmful
* **Color:** `#FF0059`
* **Effect:**

  * Burns the target every tick, dealing **1 + amplifier damage per tick**.
  * Applies burning visuals and fire damage **unless** the entity is:

    * Wet (in water, rain, or bubbles), or
    * Fire-immune / under **Fire Resistance**.
* **Notes:**

  * Much more dangerous than normal fire.
  * Even partial exposure can kill quickly without water nearby.

---

### **Attack Speed**

* **Category:** Beneficial
* **Color:** `#FFD700`
* **Effect:**

  * Adds a **50% increase to Attack Speed** (`+0.5` modifier, multiplicative).
  * Lets you swing weapons significantly faster.
* **Notes:**

  * Pairs well with melee builds.
  * Effect is permanent while active (via rings/curios).

---

### **Corrosion**

* **Category:** Harmful
* **Color:** `#00FF00`
* **Effect:**

  * Every **1 second**, damages each worn armor piece by **2 durability**.
  * If submerged in water, the effect is **instantly removed**.
* **Notes:**

  * Can rapidly destroy armor in combat if untreated.
  * Inflicted primarily by **Toxic Slimes**.
  * Visual packets broadcast damage ticks (armor break visuals).

---

### **Frost Resistance**

* **Category:** Beneficial
* **Color:** `#ADD8E6`
* **Effect:**

  * Prevents freezing damage from **powdered snow** by resetting frost ticks.
  * Gained by eating a **Frost Fruit** from Cryoheart Trees.
* **Notes:**

  * Effect duration is short, but enough to escape powdered snow traps.

---

### **Chilling**

* **Category:** Beneficial
* **Color (suggested):** `#6A5ACD` (to distinguish from Frost Resistance)
* **Effect:**

  * Protects the player from **ambient heat damage** in the **Solarblight Expanse**.
  * ⚠️ Does **not** protect against **Solar Flares** (these still apply True Fire).
* **Notes:**

  * Intended as a survival aid in extreme heat biomes.
  * Currently no additional slowdown/hostile debuff is implemented.
