/* Sample Product Catalog (Swap image paths once Krissy sends product photos) */
const products = [
  {
    id: "hair-silk-press-kit",
    name: "Empowered Silk Crown Bundle",
    category: "Hair",
    price: 45.00,
    emoji: "👑",
    image: "",
    description: "Heat-protectant serum, satin edge wrap, and shine mist curated for silky, frizz-free styles."
  },
  {
    id: "hair-satin-bonnet",
    name: "Royal Satin & Zebra Trim Bonnet",
    category: "Hair",
    price: 18.00,
    emoji: "🎀",
    image: "",
    description: "Double-lined reversible satin bonnet to lock in moisture and protect curls or silk presses overnight."
  },
  {
    id: "candle-velvet-rose",
    name: "Crimson Velvet & Rose Soy Candle",
    category: "Candles",
    price: 22.00,
    emoji: "🕯️",
    image: "",
    description: "8 oz hand-poured soy wax candle with notes of dark rose, warm amber, and spiced vanilla (45-hr burn)."
  },
  {
    id: "candle-amethyst-nights",
    name: "Amethyst Aura Lavender Candle",
    category: "Candles",
    price: 24.00,
    emoji: "🔮",
    image: "",
    description: "8 oz calming blend of French lavender, sandalwood, and bergamot for evening unwind rituals."
  },
  {
    id: "bracelet-rose-love",
    name: "Self-Love Rose Quartz Bead Bracelet",
    category: "Bracelets",
    price: 16.00,
    emoji: "🌸",
    image: "",
    description: "Hand-strung 8mm rose quartz stretch bracelet with gold-plated accent spacers for heart-centered energy."
  },
  {
    id: "bracelet-tiger-focus",
    name: "Grounded Boss Tiger's Eye Bracelet",
    category: "Bracelets",
    price: 18.00,
    emoji: "🐯",
    image: "",
    description: "Rich golden-brown tiger's eye stone bracelet designed for confidence, clarity, and protection."
  }
];

/* Krissy's Core 4 Crystals for Future Restock Waitlist */
const crystals = [
  {
    id: "rose-quartz",
    name: "Rose Quartz",
    vibe: "Unconditional Self-Love • Emotional Healing • Softness",
    desc: "Known as the stone of gentle heart energy—perfect for fresh chapters and daily self-compassion."
  },
  {
    id: "amethyst",
    name: "Amethyst",
    vibe: "Peace • Intuition • Stress Relief",
    desc: "A deep royal-purple protector stone that calms racing thoughts and supports restful sleep."
  },
  {
    id: "citrine",
    name: "Citrine",
    vibe: "Abundance • Joy • Creative Spark",
    desc: "Bright golden energy associated with confidence, manifestation, and stepping boldly into new opportunities."
  },
  {
    id: "tigers-eye",
    name: "Tiger's Eye",
    vibe: "Courage • Grounding • Focus",
    desc: "A bold protective stone that keeps you centered, sharp, and fearless under pressure."
  }
];

let activeCategory = "All";
let bag = JSON.parse(localStorage.getItem("empoweredBag")) || [];
let waitlist = JSON.parse(localStorage.getItem("empoweredCrystalWaitlist")) || [];

/* Tab Switching */
const tabButtons = document.querySelectorAll(".tab-btn");
const tabPanels = document.querySelectorAll(".tab-panel");

function switchTab(targetName) {
  tabButtons.forEach((btn) => {
    const isMatch = btn.dataset.tab === targetName;
    btn.classList.toggle("active", isMatch);
    btn.setAttribute("aria-selected", String(isMatch));
  });

  tabPanels.forEach((panel) => {
    const isMatch = panel.id === `tab-${targetName}`;
    panel.classList.toggle("active", isMatch);
    panel.hidden = !isMatch;
  });
}

tabButtons.forEach((btn) => {
  btn.addEventListener("click", () => switchTab(btn.dataset.tab));
});

/* Safe Product Grid Rendering */
function renderProducts() {
  const grid = document.getElementById("product-grid");
  grid.innerHTML = "";

  const filtered = activeCategory === "All"
    ? products
    : products.filter((item) => item.category === activeCategory);

  filtered.forEach((item) => {
    const card = document.createElement("article");
    card.className = "product-card";

    const visual = document.createElement("div");
    visual.className = "product-visual";

    const catTag = document.createElement("span");
    catTag.className = "category-tag";
    catTag.textContent = item.category;
    visual.appendChild(catTag);

    if (item.image) {
      const img = document.createElement("img");
      img.src = item.image;
      img.alt = item.name;
      visual.appendChild(img);
    } else {
      const emoji = document.createElement("span");
      emoji.className = "product-emoji-placeholder";
      emoji.textContent = item.emoji;
      visual.appendChild(emoji);
    }

    const info = document.createElement("div");
    info.className = "product-info";

    const topGroup = document.createElement("div");
    const topRow = document.createElement("div");
    topRow.className = "product-top-row";

    const title = document.createElement("h3");
    title.className = "product-title";
    title.textContent = item.name;

    const price = document.createElement("span");
    price.className = "product-price";
    price.textContent = `$${item.price.toFixed(2)}`;

    topRow.appendChild(title);
    topRow.appendChild(price);

    const desc = document.createElement("p");
    desc.className = "product-desc";
    desc.textContent = item.description;

    topGroup.appendChild(topRow);
    topGroup.appendChild(desc);

    const addBtn = document.createElement("button");
    addBtn.type = "button";
    addBtn.className = "btn-primary full-width";
    addBtn.textContent = "+ Add to Order Bag";
    addBtn.addEventListener("click", () => addToBag(item));

    info.appendChild(topGroup);
    info.appendChild(addBtn);

    card.appendChild(visual);
    card.appendChild(info);
    grid.appendChild(card);
  });
}

/* Category Filter Buttons */
document.querySelectorAll(".filter-btn").forEach((btn) => {
  btn.addEventListener("click", () => {
    document.querySelectorAll(".filter-btn").forEach((b) => b.classList.remove("active"));
    btn.classList.add("active");
    activeCategory = btn.dataset.category;
    renderProducts();
  });
});

/* Crystal Waitlist Rendering */
function renderCrystals() {
  const grid = document.getElementById("crystal-grid");
  grid.innerHTML = "";

  crystals.forEach((stone) => {
    const isJoined = waitlist.includes(stone.id);
    const card = document.createElement("div");
    card.className = "crystal-card";

    const title = document.createElement("h3");
    title.textContent = stone.name;

    const vibe = document.createElement("p");
    vibe.style.color = "#f9a8d4";
    vibe.style.fontWeight = "700";
    vibe.textContent = stone.vibe;

    const desc = document.createElement("p");
    desc.textContent = stone.desc;

    const btn = document.createElement("button");
    btn.type = "button";
    btn.className = "waitlist-btn" + (isJoined ? " joined" : "");
    btn.textContent = isJoined ? "✓ On VIP Restock List" : "+ Notify Me When Restocked";
    btn.addEventListener("click", () => {
      if (waitlist.includes(stone.id)) {
        waitlist = waitlist.filter((id) => id !== stone.id);
      } else {
        waitlist.push(stone.id);
      }
      localStorage.setItem("empoweredCrystalWaitlist", JSON.stringify(waitlist));
      renderCrystals();
    });

    card.appendChild(title);
    card.appendChild(vibe);
    card.appendChild(desc);
    card.appendChild(btn);
    grid.appendChild(card);
  });
}

/* Order Bag Logic */
function saveBag() {
  localStorage.setItem("empoweredBag", JSON.stringify(bag));
  updateBagUI();
}

function addToBag(item) {
  bag.push(item);
  saveBag();
}

function removeFromBag(index) {
  bag.splice(index, 1);
  saveBag();
}

function updateBagUI() {
  document.getElementById("bag-count").textContent = String(bag.length);
  const itemsContainer = document.getElementById("bag-items");
  itemsContainer.innerHTML = "";

  let total = 0;
  if (bag.length === 0) {
    const emptyMsg = document.createElement("p");
    emptyMsg.style.color = "#e2c6e8";
    emptyMsg.textContent = "Your order bag is empty. Add candles, hair care, or bracelets from the Shop tab!";
    itemsContainer.appendChild(emptyMsg);
  } else {
    bag.forEach((item, idx) => {
      total += item.price;
      const row = document.createElement("div");
      row.className = "bag-row";

      const label = document.createElement("span");
      label.textContent = `${item.name} ($${item.price.toFixed(2)})`;

      const removeBtn = document.createElement("button");
      removeBtn.type = "button";
      removeBtn.className = "remove-item-btn";
      removeBtn.textContent = "Remove";
      removeBtn.addEventListener("click", () => removeFromBag(idx));

      row.appendChild(label);
      row.appendChild(removeBtn);
      itemsContainer.appendChild(row);
    });
  }

  document.getElementById("bag-total").textContent = `$${total.toFixed(2)}`;
}

const bagDrawer = document.getElementById("bag-drawer");
document.getElementById("open-bag-btn").addEventListener("click", () => {
  bagDrawer.classList.add("open");
  bagDrawer.setAttribute("aria-hidden", "false");
});

document.getElementById("close-bag-btn").addEventListener("click", () => {
  bagDrawer.classList.remove("open");
  bagDrawer.setAttribute("aria-hidden", "true");
});

document.getElementById("checkout-inquiry-btn").addEventListener("click", () => {
  bagDrawer.classList.remove("open");
  bagDrawer.setAttribute("aria-hidden", "true");
  switchTab("contact");

  const notesField = document.getElementById("order-notes");
  if (bag.length > 0) {
    const summary = bag.map((i) => `- ${i.name} ($${i.price.toFixed(2)})`).join("\n");
    const total = bag.reduce((sum, i) => sum + i.price, 0);
    notesField.value = `Hi Krissy! I'd love to order:\n${summary}\nEstimated Total: $${total.toFixed(2)}`;
  }
});

/* Contact Form Submission */
document.getElementById("contact-form").addEventListener("submit", (event) => {
  event.preventDefault();
  const name = document.getElementById("customer-name").value.trim();
  const contact = document.getElementById("customer-contact").value.trim();
  const feedback = document.getElementById("form-feedback");

  feedback.textContent = `Thank you, ${name}! Your Empowered order inquiry is ready—Krissy will reach out to ${contact} shortly 💜❤️`;
});

/* Initialize */
renderProducts();
renderCrystals();
updateBagUI();
