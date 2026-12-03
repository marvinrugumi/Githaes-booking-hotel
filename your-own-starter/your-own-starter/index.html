const hotels = [
  {
    id: "casa-luce",
    name: "Casa Luce",
    location: "Amalfi Coast, Italy",
    city: "amalfi coast",
    price: 285,
    rating: 4.98,
    reviews: 124,
    category: "coastal",
    type: "Cliffside boutique hotel",
    tag: "A guest favorite",
    perk: "Sea views · Breakfast included",
    guests: 2,
    image: "https://images.unsplash.com/photo-1533105079780-92b9be482077?auto=format&fit=crop&w=900&q=82",
  },
  {
    id: "the-hoxton",
    name: "The Hoxton, Shoreditch",
    location: "London, United Kingdom",
    city: "london",
    price: 198,
    rating: 4.91,
    reviews: 208,
    category: "city",
    type: "Design hotel",
    tag: "Made for wandering",
    perk: "Neighborhood favorite · Café",
    guests: 2,
    image: "https://images.unsplash.com/photo-1511818966892-d7d671e672a2?auto=format&fit=crop&w=900&q=82",
  },
  {
    id: "casa-maca",
    name: "Casa Maca",
    location: "Ibiza, Spain",
    city: "ibiza",
    price: 340,
    rating: 4.96,
    reviews: 86,
    category: "coastal",
    type: "Countryside finca",
    tag: "Slow mornings",
    perk: "Mountain views · Pool",
    guests: 4,
    image: "https://images.unsplash.com/photo-1571896349842-33c89424de2d?auto=format&fit=crop&w=900&q=82",
  },
  {
    id: "kinfolk",
    name: "Kinfolk Lodge",
    location: "Kyoto, Japan",
    city: "kyoto",
    price: 224,
    rating: 4.97,
    reviews: 71,
    category: "design",
    type: "Design ryokan",
    tag: "A quieter kind of stay",
    perk: "Garden suite · Tea ceremony",
    guests: 2,
    image: "https://images.unsplash.com/photo-1493976040374-85c8e12f0c0e?auto=format&fit=crop&w=900&q=82",
  },
  {
    id: "pine-hollow",
    name: "Pine Hollow Cabin",
    location: "Catskills, New York",
    city: "catskills",
    price: 176,
    rating: 4.94,
    reviews: 103,
    category: "nature",
    type: "Forest cabin",
    tag: "Unplug and unwind",
    perk: "Private hot tub · Fireplace",
    guests: 4,
    image: "https://images.unsplash.com/photo-1449158743715-0a90ebb6d2d8?auto=format&fit=crop&w=900&q=82",
  },
  {
    id: "la-banque",
    name: "La Banane",
    location: "Montauk, New York",
    city: "montauk",
    price: 315,
    rating: 4.92,
    reviews: 59,
    category: "coastal",
    type: "Seaside boutique hotel",
    tag: "Summer, a little longer",
    perk: "Walk to the beach · Pool",
    guests: 2,
    image: "https://images.unsplash.com/photo-1571896349842-33c89424de2d?auto=format&fit=crop&w=900&q=82",
  },
];

const hotelGrid = document.querySelector("#hotel-grid");
const emptyState = document.querySelector("#empty-state");
const searchForm = document.querySelector("#search-form");
const destinationInput = document.querySelector("#destination");
const checkInInput = document.querySelector("#check-in");
const checkOutInput = document.querySelector("#check-out");
const guestsInput = document.querySelector("#guests");
const searchHint = document.querySelector("#search-hint");
const resultsSummary = document.querySelector("#results-summary");
const sortBy = document.querySelector("#sort-by");
const bookingDialog = document.querySelector("#booking-dialog");
const toast = document.querySelector("#toast");

let activeCategory = "all";
let destinationQuery = "";
let stayDates = null;
let selectedHotel = null;
const favorites = new Set();
let toastTimeout;

const formatDate = (date) => date.toLocaleDateString(undefined, { month: "short", day: "numeric" });

function getVisibleHotels() {
  let visible = hotels.filter((hotel) => {
    const matchesCategory = activeCategory === "all" || hotel.category === activeCategory;
    const matchesDestination = !destinationQuery
      || hotel.location.toLowerCase().includes(destinationQuery)
      || hotel.city.includes(destinationQuery);
    const matchesGuests = !stayDates || hotel.guests >= stayDates.guests;
    return matchesCategory && matchesDestination && matchesGuests;
  });

  if (sortBy.value === "price-low") visible = [...visible].sort((a, b) => a.price - b.price);
  if (sortBy.value === "price-high") visible = [...visible].sort((a, b) => b.price - a.price);
  if (sortBy.value === "rating") visible = [...visible].sort((a, b) => b.rating - a.rating);
  return visible;
}

function renderHotels() {
  const visible = getVisibleHotels();
  hotelGrid.innerHTML = visible.map((hotel) => `
    <article class="hotel-card">
      <div class="hotel-photo-wrap">
        <img class="hotel-photo" src="${hotel.image}" alt="${hotel.name} in ${hotel.location}" loading="lazy" />
        <span class="photo-tag">${hotel.tag}</span>
        <button class="favorite-button" type="button" data-favorite="${hotel.id}" aria-label="${favorites.has(hotel.id) ? "Remove " + hotel.name + " from" : "Add " + hotel.name + " to"} favorites" aria-pressed="${favorites.has(hotel.id)}">${favorites.has(hotel.id) ? "♥" : "♡"}</button>
      </div>
      <div class="hotel-info">
        <div class="hotel-location-line">
          <span class="hotel-location">${hotel.location}</span>
          <span class="hotel-rating"><span class="rating-star">★</span>${hotel.rating} <span>(${hotel.reviews})</span></span>
        </div>
        <h3 class="hotel-name">${hotel.name}</h3>
        <div class="hotel-bottom">
          <span class="hotel-perk">${hotel.perk}</span>
          <span class="hotel-price">$${hotel.price} <span>/ night</span></span>
        </div>
        <div class="hotel-actions">
          <span class="hotel-type">${hotel.type}</span>
          <button class="details-button" type="button" data-book="${hotel.id}">View stay <span aria-hidden="true">→</span></button>
        </div>
      </div>
    </article>
  `).join("");

  emptyState.hidden = visible.length > 0;
  hotelGrid.hidden = visible.length === 0;
  if (destinationQuery && visible.length > 0) {
    resultsSummary.textContent = `A few places we love in ${destinationInput.value.trim()}.`;
  } else if (stayDates && visible.length > 0) {
    resultsSummary.textContent = `Thoughtful stays for ${stayDates.guests} ${stayDates.guests === 1 ? "guest" : "guests"}${stayDates.checkIn ? ` · ${formatDate(stayDates.checkIn)} – ${formatDate(stayDates.checkOut)}` : ""}.`;
  } else if (activeCategory !== "all" && visible.length > 0) {
    const label = document.querySelector(".category-chip.active").textContent.trim().replace(/^[^\w]+/, "").trim();
    resultsSummary.textContent = `A few handpicked ${label.toLowerCase()} to get you dreaming.`;
  } else {
    resultsSummary.textContent = "Unforgettable stays for wherever the mood takes you.";
  }
}

document.querySelector(".category-list").addEventListener("click", (event) => {
  const button = event.target.closest("[data-category]");
  if (!button) return;
  activeCategory = button.dataset.category;
  document.querySelectorAll(".category-chip").forEach((chip) => {
    const isActive = chip === button;
    chip.classList.toggle("active", isActive);
    chip.setAttribute("aria-pressed", String(isActive));
  });
  renderHotels();
});

hotelGrid.addEventListener("click", (event) => {
  const favoriteButton = event.target.closest("[data-favorite]");
  if (favoriteButton) {
    const { favorite: hotelId } = favoriteButton.dataset;
    if (favorites.has(hotelId)) {
      favorites.delete(hotelId);
      showToast("Removed from your saved stays");
    } else {
      favorites.add(hotelId);
      showToast("Saved for a little daydreaming");
    }
    renderHotels();
    return;
  }

  const bookButton = event.target.closest("[data-book]");
  if (bookButton) openBooking(hotels.find((hotel) => hotel.id === bookButton.dataset.book));
});

searchForm.addEventListener("submit", (event) => {
  event.preventDefault();
  searchHint.textContent = "";

  const destination = destinationInput.value.trim().toLowerCase();
  const checkIn = checkInInput.value ? new Date(`${checkInInput.value}T00:00:00`) : null;
  const checkOut = checkOutInput.value ? new Date(`${checkOutInput.value}T00:00:00`) : null;

  if ((checkIn && checkOut && checkOut <= checkIn) || (checkIn && !checkOut) || (!checkIn && checkOut)) {
    searchHint.textContent = "Add valid check-in and check-out dates to search for your stay.";
    return;
  }

  destinationQuery = destination;
  stayDates = {
    checkIn,
    checkOut,
    guests: Number(guestsInput.value),
  };
  activeCategory = "all";
  document.querySelectorAll(".category-chip").forEach((chip) => {
    const isActive = chip.dataset.category === "all";
    chip.classList.toggle("active", isActive);
    chip.setAttribute("aria-pressed", String(isActive));
  });
  renderHotels();
  document.querySelector("#stays").scrollIntoView({ behavior: "smooth", block: "start" });
});

checkInInput.addEventListener("change", () => {
  checkOutInput.min = checkInInput.value || "";
  if (checkOutInput.value && checkInInput.value && checkOutInput.value <= checkInInput.value) {
    checkOutInput.value = "";
  }
});

sortBy.addEventListener("change", renderHotels);

document.querySelector("#reset-search").addEventListener("click", () => {
  destinationInput.value = "";
  checkInInput.value = "";
  checkOutInput.value = "";
  checkOutInput.min = "";
  guestsInput.value = "2";
  destinationQuery = "";
  stayDates = null;
  activeCategory = "all";
  sortBy.value = "recommended";
  renderHotels();
});

function openBooking(hotel) {
  if (!hotel) return;
  selectedHotel = hotel;
  document.querySelector("#dialog-title").textContent = hotel.name;
  document.querySelector("#dialog-location").textContent = `${hotel.location} · ${hotel.type}`;
  document.querySelector("#dialog-image").style.backgroundImage = `url("${hotel.image}")`;

  const nights = stayDates?.checkIn && stayDates?.checkOut
    ? Math.round((stayDates.checkOut - stayDates.checkIn) / 86400000)
    : null;
  const guestCount = stayDates?.guests || 2;
  const total = nights ? hotel.price * nights : null;
  const details = [
    ["Check in", stayDates?.checkIn ? formatDate(stayDates.checkIn) : "Choose your dates"],
    ["Check out", stayDates?.checkOut ? formatDate(stayDates.checkOut) : "Choose your dates"],
    ["Guests", `${guestCount} ${guestCount === 1 ? "guest" : "guests"}`],
  ];
  if (total) details.push(["Estimated total", `$${total.toLocaleString()} · ${nights} ${nights === 1 ? "night" : "nights"}`]);
  document.querySelector("#dialog-details").innerHTML = details.map(([label, value]) => `
    <div class="dialog-detail"><span>${label}</span><span>${value}</span></div>
  `).join("");
  document.querySelector("#dialog-message").textContent = "";
  bookingDialog.showModal();
}

document.querySelector("#dialog-close").addEventListener("click", () => bookingDialog.close());
bookingDialog.addEventListener("click", (event) => {
  if (event.target === bookingDialog) bookingDialog.close();
});
document.querySelector("#dialog-confirm").addEventListener("click", () => {
  if (!selectedHotel) return;
  bookingDialog.close();
  showToast(`${selectedHotel.name} is ready for your next getaway`);
});

function showToast(message) {
  toast.textContent = message;
  toast.classList.add("visible");
  window.clearTimeout(toastTimeout);
  toastTimeout = window.setTimeout(() => toast.classList.remove("visible"), 2600);
}

document.querySelector("#newsletter-form").addEventListener("submit", (event) => {
  event.preventDefault();
  const emailInput = document.querySelector("#email");
  document.querySelector("#newsletter-message").textContent = "You’re on the list. Keep an eye on your inbox.";
  emailInput.value = "";
});

document.querySelector("#sign-in-button").addEventListener("click", () => {
  showToast("Guest accounts are coming soon");
});

renderHotels();
