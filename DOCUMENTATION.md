# Pabili: plan your basket before you spend

A friendly grocery budget planner for supermarkets and local markets that
compares store prices, checks nutrition facts, and balances your budget
using **Linear Algebra**. It is built for **MATH 018 Long Exam 2
(Linear Algebra Programming Project)**. Totals, store comparison, nutrition
dot products, and cosine-similarity "cheaper swaps" are all computed with
classes written from scratch, with no math libraries.

---

## 1. How to run the program

Requirements: any modern web browser (Chrome, Edge, Firefox, Safari).
No other installation, no build step, no libraries to download.

1. Download or unzip the project folder `pabili`.
2. Open `index.html` by double-clicking it (or drag it into a browser window).
3. That's it. The app runs fully offline.
   *(If you are online, it also loads Google Fonts for nicer text. Offline, it falls back to system fonts.)*
4. Online access (ctrl + click the link) https://sulit-pack-solver.vercel.app/

## 2. How to use the app
1. On the front screen, tap "Continue my basket" button.
2. Choose a store type at the top: "Grocery", "Mini-mart", or "Sari-sari"   
   Prices change per store.

3. Tap the yellow "Budget" button to set your budget.

4. Tap a "Start fast" to get a bundle, or browse the shelves and tap "＋ Add" 
   to add the product. Use "− or +" to change quantity.

5. The bar at the bottom shows your total and how much budget is left.

6. Tap "🧾 View list" to see:
    - whether the basket fits the budget,
    - the same basket priced in all three store types,
    - "cheaper swaps" (similar product, similar size) and a "Swap until it    
       fits" button,
    - your shopping list to tick off, with "Share" and "Copy",
    - "How was this computed?", which shows the actual Linear Algebra for your 
       basket.

## 3. Notes and credits
    - Prices are hardcoded sample estimates (approximate SRP) for planning only, not live prices.
    - Your basket and budget are saved in your own browser (localStorage). Nothing is sent anywhere.
    - No third-party code libraries are used (React is bundled inside index.html).

