
# ⚖️ **Hick’s Law (More Choices = Slow Decisions)**

## **Scenario 1 — Food Delivery Filters**

### **Problem (Detailed):**

* User landing page par 20–25 filters ek hi jagah stacked hain: *Cuisine, Dietary Preference, Budget, Delivery Time, Rating, Offers, New Restaurants, Dietary Restrictions, Meal Type, Chef Specials* etc.
* User ka visual scanning time dramatically increase hota hai.
* User ko unclear hota hai ki sabse pehle kya choose kare, because **no guidance or hierarchy**.
* Cognitive load itna increase hota hai ki user default behavior — *exit or skip* — choose karta hai.

### **Solution (Detailed):**

* Filters ko **3 logical categories** mein group karo:
  **Food Type**, **Price**, **Delivery Preferences**.
* Other filters ko **“More Filters”** expandable drawer mein daalo.
* “Popular near you” jaisa **smart preset** detect kar ke auto-suggest karo.
* User ko **guided decision-making** do→ fewer choices → faster action.

---

## **Scenario 2 — Sign-up Form Overload**

### **Problem:**

* Registration form ke 15 fields ek screen par → name, email, password, address, referral code, interests, occupation, newsletter choices, etc.
* User ko lagta hai: “Itna saara data kyu chahiye?”
* User trust drop hota hai because unnecessary information demand = security doubts.
* Mobile users ke liye scrolling too long → abandonment rate spike.

### **Solution:**

* Only **4 essential fields** upfront: Name, Email, Password, Phone.
* Remaining fields ko **Optional → “Complete Profile After Signup”** step mein shift karo.
* Progress indicator add karo so users know it's short.
* Conversion rate drastically improve hota hai because friction reduce hoti hai.

---

## **Scenario 3 — Streaming App Content Overload**

### **Problem:**

* Homepage par 100+ movies, shows, thumbnails ek hi level par.
* No relevant recommendations, no grouping → user feels lost.
* Paradox of choice kicks in: more choices = paralysis.

### **Solution:**

* Categories create karo:

  * **Top Picks for You**
  * **Continue Watching**
  * **Trending in Your Area**
  * **Recommended Genres**
* Algorithm-based highlights for fast decision-making.
* UX shift from “scroll and search” → “instant selection”.

---

# 🎯 **Fitts’s Law (Bigger + Closer Targets = Faster Interaction)**

## **Scenario 1 — Small Submit Button**

### **Problem:**

* Mobile banking app ka “Submit/Pay” button 10mm se chhota.
* Button edge ke kareeb, thumb reach awkward.
* Users repeatedly mis-tap → payment failures, repeated attempts.
* Elderly users ke liye almost impossible.

### **Solution:**

* Minimum **44px/48dp** tap target follow karo.
* Button ko **center** ya **natural thumb zone** me rakho (bottom-center).
* Full-width primary button use karo.
* Hit-area padding increase karo.

---

## **Scenario 2 — Tiny Close Button**

### **Problem:**

* Pop-up ka X icon 12px → visually small + touch area even smaller.
* Mobile users baar-baar galti se ad banner click kar dete hain.
* Rage clicks generate → user irritation + distrust.

### **Solution:**

* Close button = **24–28px** with **minimum 44px touch area**.
* Ample spacing from edges.
* Icon ko high-contrast color do.

---

## **Scenario 3 — Narrow Dropdown Items**

### **Problem:**

* Dropdown menu me 20 items, each item is too thin vertically.
* Cursor/Thumb easily slip ho jata hai → wrong selection.
* High error rate, especially forms me.

### **Solution:**

* Dropdown item height = minimum **40–44px**.
* Hover/active state ko bold karo.
* Items ko left-aligned + ample padding ke saath show karo.
* Frequently used choices ko top par rakho.

---

# 🌐 **Jakob’s Law (Users Expect Familiar Designs)**

## **Scenario 1 — Cart Icon in Wrong Place**

### **Problem:**

* Cart icon top-left.
* Every other e-commerce site uses top-right, so user muscle memory fail hoti hai.
* Users repeatedly tap top-right expecting cart → error rate high.

### **Solution:**

* Cart icon ko top-right shift karo → universal pattern.
* Familiarity reduces cognitive load.

---

## **Scenario 2 — Search Bar Bottom Mein**

### **Problem:**

* Search bar footer me place kiya gaya kreativ banne ke liye.
* Par users ki expectation: “Search is always at top.”
* Users bar-bar top area me tap karte hain → wasted effort.

### **Solution:**

* Search bar ko top-center move karo.
* Visual prominence ↑, user comfort ↑.

---

## **Scenario 3 — Settings Hidden Randomly**

### **Problem:**

* Settings ko random menu item ke beech me daal diya.
* Users expect settings under **profile/avatar dropdown**.
* Confusion + support tickets rise.

### **Solution:**

* Settings ko top-right avatar menu me rakho.
* Common design language adopt karo.

---

# 🧠 **Miller’s Law (Short-term Memory = 7±2 Items)**

## **Scenario 1 — Overloaded Onboarding Tutorial**

### **Problem:**

* 12 steps ek hi slide pe explain kiye gye → way too much information.
* User recall near-zero.
* Visual clutter = poor learning.

### **Solution:**

* Steps ko 3–4 ke **clusters/chunks** me divide karo.
* Sequential screens with progress indicator.
* Micro-learning format follow karo.

---

## **Scenario 2 — 15-item Sidebar Menu**

### **Problem:**

* SaaS app ka sidebar 15 main items se filled hai.
* User ko yaad nahi rehta kya kahan tha.
* Cognitive overload → search dependency increase.

### **Solution:**

* Sidebar = 5–7 essential items
* Remaining → category-based submenus
* Icons + labels = quick pattern recognition

---

## **Scenario 3 — Too Many Simultaneous Tooltips**

### **Problem:**

* 10 floating tooltips appear when user first opens app.
* User overwhelmed, ignores all.
* Tooltips lose impact.

### **Solution:**

* Progressive disclosure:

  * Show 2–3 relevant tooltips based on user flow.
  * Hide advanced tips until needed.

---

# 🎨 **Aesthetic–Usability Effect**

## **Scenario 1 — Dull Banking App**

### **Problem:**

* App functional but grey UI, dense text, old icons.
* User perceives it unsafe and complicated.

### **Solution:**

* Modern palette
* Clean typography
* Spacious layout
* Better iconography
  → perceived usability ↑

---

## **Scenario 2 — Travel Website Visual Chaos**

### **Problem:**

* 5 fonts, bright banners, cluttered images.
* User feels overwhelmed → “Yeh site spammy lag rahi hai.”

### **Solution:**

* Minimal theme
* Prominent hero image
* Soft color palette
* Controlled typography

---

## **Scenario 3 — Plain Black-White Forms**

### **Problem:**

* Monochrome, boring, intimidating.
* Users assume filling it will be difficult.

### **Solution:**

* Subtle colors
* Icons
* Soft shadows
* Better spacing
  → psychological ease of use ↑

---

# 👥 **Law of Proximity**

## **Scenario 1 — Save & Delete Too Close**

### **Problem:**

* Buttons adjacent with same style.
* Users accidentally delete.

### **Solution:**

* Extra spacing
* Color separation
* Primary/Secondary hierarchy

---

## **Scenario 2 — Price Far from Product Info**

### **Problem:**

* Price bottom me, title top me.
* Association break hoti hai.

### **Solution:**

* Price/title/image ko tight grouping.

---

## **Scenario 3 — Misaligned Labels**

### **Problem:**

* Labels and fields far
* Eye travel ↑ → form speed ↓

### **Solution:**

* Labels directly above input
* Vertical stack

---

# 🔲 **Law of Prägnanz (Simplicity)**

## **Scenario 1 — Messy Infographic**

### **Problem:**

* Too many shapes
* Users can’t interpret flow

### **Solution:**

* Simple geometric shapes
* Clear arrows
* Section-based grouping

---

## **Scenario 2 — Complex Logo**

### **Problem:**

* Does not scale well
* Users can’t recall shape

### **Solution:**

* Minimum shapes
* Icon-like silhouette

---

## **Scenario 3 — Overcrowded Dashboard**

### **Problem:**

* 8 charts together
* Data hard to digest

### **Solution:**

* Highlight 2–3 KPIs
* Rest as drill-down

---

# 🌟 **Von Restorff Effect**

## **Scenario 1 — Important Notification Hidden**

### **Problem:**

* Same grey style
* User misses alert

### **Solution:**

* Strong color
* Icon
* Visual separation

---

## **Scenario 2 — CTA Same as Other Buttons**

### **Problem:**

* No visual priority
* User confused

### **Solution:**

* Bright contrasting color
* Larger size
* Unique shape if needed

---

## **Scenario 3 — Important Event Not Standing Out**

### **Problem:**

* Calendar entries identical
* Critical event ignored

### **Solution:**

* Badge, highlight, icon
* Color accent
