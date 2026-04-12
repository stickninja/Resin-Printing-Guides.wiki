# UVtools Resin Print Optimization Guide

[cite_start]This guide outlines the workflow for optimizing resin 3D prints using **UVtools** to improve bed adhesion and print quality[cite: 1, 2].

---

## 1. Accessing Suggestions
1.  [cite_start]Open your file in **UVtools**[cite: 5].
2.  [cite_start]Click the **Gear Icon** (Settings) in the top-left corner of the "Suggestions" pane[cite: 6].
3.  [cite_start]Navigate through the sidebar menu in the **Suggestions settings** window to configure parameters[cite: 7].

## 2. Bottom Layers
* [cite_start]**Purpose:** Ensures the model adheres firmly to the build plate[cite: 9].
* [cite_start]**Action:** Toggle **Bottom layers** to **ON**[cite: 10].
* [cite_start]**Recommended Value:** **2 to 3 layers**[cite: 11].
* [cite_start]**Logic:** Minimizing these layers prevents excessive elephant’s foot while maintaining a strong foundation[cite: 12].

## 3. Transition Layers
* [cite_start]**Purpose:** Gradually reduces exposure time to prevent delamination or "raft peeling"[cite: 14].
* [cite_start]**Action:** Toggle **Transition layers** to **ON**[cite: 15].
* **Settings:**
    * [cite_start]**Transition type:** Linear[cite: 17].
    * [cite_start]**Transition layers:** **8 to 10** for a smooth gradient[cite: 18].

## 4. Wait Time Before Cure (Rest Time)
* [cite_start]**Purpose:** Allows resin to settle after the build plate reaches the cure position, reducing "blooming" and improving accuracy[cite: 20, 21].
* **Settings:**
    * [cite_start]**Set type:** Fixed[cite: 23].
    * [cite_start]**Wait time (Bottom):** **30.00s** (for maximum adhesion)[cite: 24].
    * [cite_start]**Wait time (Normal):** **2.00s**[cite: 25].
    * [cite_start]**Transition:** Set to **8** to gradually decrease wait time from 30s to 2s[cite: 26].

## 5. Wait Time After Cure
* [cite_start]**Purpose:** Allows the newly cured layer to cool and harden before pulling away from the FEP film[cite: 28].
* **Settings:**
    * [cite_start]**Wait time (Bottom):** **4.00s**[cite: 30].
    * [cite_start]**Wait time (Normal):** **1.00s**[cite: 31].

## 6. Layer Height & Model Position
* [cite_start]**Layer Height:** Ensure this matches your slicer settings (e.g., **0.050mm**)[cite: 33]. [cite_start]Avoid changing this in UVtools to prevent stepping issues[cite: 34].
* [cite_start]**Model Position:** If the model is near the screen edge, apply a safety margin (e.g., **50px**) to avoid LCD edge curing issues[cite: 35].

---

## Finalizing Changes
1.  [cite_start]Click **Apply** after adjusting each section[cite: 37].
2.  [cite_start]Click **Yes** when the "Save suggestion changes?" prompt appears[cite: 38].
3.  [cite_start]Click the **Apply** button in the main UVtools sidebar to update the file[cite: 39].

> [!TIP]
> [cite_start]**Pro Tip:** For **Anycubic Water Washable Grey**, longer "Wait Before Cure" times help prevent "cloudiness" caused by trapped resin movement[cite: 40].