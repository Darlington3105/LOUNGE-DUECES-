import { useState, useEffect } from "react";

/**
 * localStorage-backed storage shim.
 * Mimics the same get/set/delete/list interface used by the Claude artifact
 * environment's `window.storage`, so the rest of the app code is unchanged.
 *
 * NOTE: localStorage is per-browser/per-device only. It does NOT sync data
 * between different people's phones or browsers. If you want bookings to be
 * truly shared in real time across everyone who opens the site, you'll need
 * a real backend (Firebase, Supabase, etc.) instead of localStorage.
 */
const storage = {
  async get(key) {
    try {
      const value = localStorage.getItem(key);
      if (value === null) return null;
      return { key, value };
    } catch (e) {
      return null;
    }
  },
  async set(key, value) {
    try {
      localStorage.setItem(key, value);
      return { key, value };
    } catch (e) {
      return null;
    }
  },
  async delete(key) {
    try {
      localStorage.removeItem(key);
      return { key, deleted: true };
    } catch (e) {
      return null;
    }
  },
  async list(prefix = "") {
    try {
      const keys = Object.keys(localStorage).filter(k => k.startsWith(prefix));
      return { keys };
    } catch (e) {
      return null;
    }
  },
};

const CONTACT = "0544745373";

const DEFAULT_TIERS = [
  {
    name: "Standard",
    price: "GH₵1,000",
    amount: 1000,
    perks: ["Reserved table", "Welcome drinks", "General seating area"],
    color: "#C8A96E",
    maxTables: 0,
  },
  {
    name: "VIP",
    price: "GH₵5,000",
    amount: 5000,
    perks: ["Prime table location", "2 bottles included", "Dedicated waitstaff", "Priority entry"],
    color: "#9B6FD4",
    maxTables: 0,
  },
  {
    name: "Premium",
    price: "GH₵10,000",
    amount: 10000,
    perks: ["Best table in the house", "4 bottles included", "Private area", "Red carpet entry", "Personal host"],
    color: "#D4AF37",
    maxTables: 0,
  },
];

const VENUE_AREAS = [
  {
    name: "Indoor",
    description: "Main lounge floor with full club atmosphere, sound system, and dance floor access.",
    icon: "🏠",
  },
  {
    name: "Outdoor Terrace & Bar",
    description: "Open-air vibes under the stars with full bar access. The perfect blend of cool and exclusive.",
    icon: "🌙",
  },
];

function buildDisplay(d) {
  const dayNames = ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"];
  const monthNames = ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"];
  return `${dayNames[d.getDay()]}, ${d.getDate()} ${monthNames[d.getMonth()]}`;
}

const DEFAULT_HOLIDAYS = [
  { date: "2026-07-01", label: "Republic Day" },
  { date: "2026-09-21", label: "Founder's Day" },
  { date: "2026-12-04", label: "Farmer's Day" },
  { date: "2026-12-25", label: "Christmas Day" },
  { date: "2026-12-26", label: "Boxing Day" },
];

// Upcoming weekends + admin-managed holidays + admin-added custom dates
function getUpcomingDates(holidays = DEFAULT_HOLIDAYS, customDates = []) {
  const today = new Date();
  today.setHours(0, 0, 0, 0);
  const dates = [];

  const d = new Date(today);
  let weekendsFound = 0;
  while (weekendsFound < 12) {
    d.setDate(d.getDate() + 1);
    const day = d.getDay();
    if (day === 5 || day === 6 || day === 0) {
      const iso = d.toISOString().split("T")[0];
      const holiday = holidays.find((h) => h.date === iso);
      dates.push({
        iso,
        display: buildDisplay(d),
        holiday: holiday ? holiday.label : null,
        dayOfWeek: day,
      });
      if (day === 5) weekendsFound++;
    }
  }

  // Add holidays that fall on non-weekend days
  holidays.forEach((h) => {
    const hDate = new Date(h.date + "T00:00:00");
    if (hDate > today && !dates.find((d) => d.iso === h.date)) {
      dates.push({
        iso: h.date,
        display: buildDisplay(hDate),
        holiday: h.label,
        dayOfWeek: hDate.getDay(),
      });
    }
  });

  // Add admin's manually added custom dates
  customDates.forEach((iso) => {
    const cDate = new Date(iso + "T00:00:00");
    if (cDate >= today && !dates.find((d) => d.iso === iso)) {
      const holiday = holidays.find((h) => h.date === iso);
      dates.push({
        iso,
        display: buildDisplay(cDate),
        holiday: holiday ? holiday.label : null,
        dayOfWeek: cDate.getDay(),
        custom: true,
      });
    }
  });

  return dates.sort((a, b) => a.iso.localeCompare(b.iso));
}

export default function LoungeReservation() {
  const [step, setStep] = useState("home");
  const [siteUrl, setSiteUrl] = useState("");
  const [savedUrl, setSavedUrl] = useState("");
  const [holidays, setHolidays] = useState(DEFAULT_HOLIDAYS);
  const [customDates, setCustomDates] = useState([]);
  const [dates, setDates] = useState(() => getUpcomingDates(DEFAULT_HOLIDAYS, []));
  const [newHolidayDate, setNewHolidayDate] = useState("");
  const [newHolidayLabel, setNewHolidayLabel] = useState("");
  const [newCustomDate, setNewCustomDate] = useState("");
  const [selectedDate, setSelectedDate] = useState(null);
  const [selectedTier, setSelectedTier] = useState(null);
  const [selectedArea, setSelectedArea] = useState(null);
  const [form, setForm] = useState({ name: "", phone: "", guests: "2", notes: "" });
  const [errors, setErrors] = useState({});
  const [bookings, setBookings] = useState([]);
  const [loading, setLoading] = useState(false);
  const [submittedRef, setSubmittedRef] = useState(null);
  const [submittedCode, setSubmittedCode] = useState(null);
  const [isAdmin, setIsAdmin] = useState(false);
  const [adminPin, setAdminPin] = useState("");
  const [adminError, setAdminError] = useState("");
  const [tiers, setTiers] = useState(DEFAULT_TIERS);
  const [editTiers, setEditTiers] = useState(DEFAULT_TIERS);
  const [tiersSaved, setTiersSaved] = useState(false);
  const [guestSearch, setGuestSearch] = useState("");
  const [occasionTypes, setOccasionTypes] = useState(["Ladies Night", "Birthday Bash", "Throwback Night"]);
  const [newOccasionType, setNewOccasionType] = useState("");
  const [dateOccasions, setDateOccasions] = useState({});
  const [editingDateOccasion, setEditingDateOccasion] = useState(null);
  const [confirmDeleteRef, setConfirmDeleteRef] = useState(null);
  const [copiedRef, setCopiedRef] = useState(null);
  const [editingItemsRef, setEditingItemsRef] = useState(null);
  const [newItem, setNewItem] = useState({ name: "", qty: "1", price: "" });
  const [drinkMenu, setDrinkMenu] = useState([]);
  const [newDrinkName, setNewDrinkName] = useState("");
  const [newDrinkPrice, setNewDrinkPrice] = useState("");
  const [selectedMenuDrink, setSelectedMenuDrink] = useState("");

  const ADMIN_PIN = "274123"; // change this to whatever PIN you want admins to use

  function handleAdminLogin() {
    if (adminPin === ADMIN_PIN) {
      setIsAdmin(true);
      setAdminError("");
      setStep("admin");
    } else {
      setAdminError("Incorrect PIN");
    }
  }

  useEffect(() => {
    async function load() {
      try {
        const res = await storage.get("dueces-bookings");
        if (res) setBookings(JSON.parse(res.value));
      } catch (e) {}
    }
    load();
  }, []);

  useEffect(() => {
    async function loadUrl() {
      try {
        const res = await storage.get("dueces-site-url");
        if (res) {
          setSavedUrl(res.value);
          setSiteUrl(res.value);
        }
      } catch (e) {}
    }
    loadUrl();
  }, []);

  useEffect(() => {
    async function loadTiers() {
      try {
        const res = await storage.get("dueces-tiers");
        if (res) {
          const parsed = JSON.parse(res.value);
          setTiers(parsed);
          setEditTiers(parsed);
        }
      } catch (e) {}
    }
    loadTiers();
  }, []);

  async function saveTiers() {
    const cleaned = editTiers.map(t => ({
      ...t,
      amount: Number(t.amount) || 0,
      price: `GH₵${Number(t.amount).toLocaleString()}`,
      maxTables: Number(t.maxTables) || 0,
    }));
    setTiers(cleaned);
    setEditTiers(cleaned);
    try {
      await storage.set("dueces-tiers", JSON.stringify(cleaned));
      setTiersSaved(true);
      setTimeout(() => setTiersSaved(false), 2000);
    } catch (e) {}
  }

  function updateTierField(index, field, value) {
    const updated = editTiers.map((t, i) => i === index ? { ...t, [field]: value } : t);
    setEditTiers(updated);
  }

  // Load admin-managed holidays + custom dates from storage
  useEffect(() => {
    async function loadDateSettings() {
      let loadedHolidays = DEFAULT_HOLIDAYS;
      let loadedCustom = [];
      try {
        const res = await storage.get("dueces-holidays");
        if (res) loadedHolidays = JSON.parse(res.value);
      } catch (e) {}
      try {
        const res2 = await storage.get("dueces-custom-dates");
        if (res2) loadedCustom = JSON.parse(res2.value);
      } catch (e) {}
      setHolidays(loadedHolidays);
      setCustomDates(loadedCustom);
      setDates(getUpcomingDates(loadedHolidays, loadedCustom));
    }
    loadDateSettings();
  }, []);

  async function persistHolidays(updated) {
    setHolidays(updated);
    setDates(getUpcomingDates(updated, customDates));
    try {
      await storage.set("dueces-holidays", JSON.stringify(updated));
    } catch (e) {}
  }

  async function persistCustomDates(updated) {
    setCustomDates(updated);
    setDates(getUpcomingDates(holidays, updated));
    try {
      await storage.set("dueces-custom-dates", JSON.stringify(updated));
    } catch (e) {}
  }

  function addHoliday() {
    if (!newHolidayDate || !newHolidayLabel.trim()) return;
    const updated = [...holidays, { date: newHolidayDate, label: newHolidayLabel.trim() }];
    persistHolidays(updated);
    setNewHolidayDate("");
    setNewHolidayLabel("");
  }

  function removeHoliday(date) {
    const updated = holidays.filter(h => h.date !== date);
    persistHolidays(updated);
  }

  function addCustomDate() {
    if (!newCustomDate) return;
    if (customDates.includes(newCustomDate)) return;
    const updated = [...customDates, newCustomDate];
    persistCustomDates(updated);
    setNewCustomDate("");
  }

  function removeCustomDate(iso) {
    const updated = customDates.filter(d => d !== iso);
    persistCustomDates(updated);
  }

  // Load drink menu from storage
  useEffect(() => {
    async function loadDrinkMenu() {
      try {
        const res = await storage.get("dueces-drink-menu");
        if (res) setDrinkMenu(JSON.parse(res.value));
      } catch (e) {}
    }
    loadDrinkMenu();
  }, []);

  async function persistDrinkMenu(updated) {
    setDrinkMenu(updated);
    try {
      await storage.set("dueces-drink-menu", JSON.stringify(updated));
    } catch (e) {}
  }

  function addDrinkToMenu() {
    const name = newDrinkName.trim();
    const price = Number(newDrinkPrice);
    if (!name || !price) return;
    const drink = { id: Date.now().toString(), name, price };
    persistDrinkMenu([...drinkMenu, drink]);
    setNewDrinkName("");
    setNewDrinkPrice("");
  }

  function removeDrinkFromMenu(id) {
    persistDrinkMenu(drinkMenu.filter(d => d.id !== id));
  }

  useEffect(() => {
    async function loadOccasions() {
      try {
        const res = await storage.get("dueces-occasion-types");
        if (res) setOccasionTypes(JSON.parse(res.value));
      } catch (e) {}
      try {
        const res2 = await storage.get("dueces-date-occasions");
        if (res2) setDateOccasions(JSON.parse(res2.value));
      } catch (e) {}
    }
    loadOccasions();
  }, []);

  async function addOccasionType() {
    const name = newOccasionType.trim();
    if (!name || occasionTypes.includes(name)) return;
    const updated = [...occasionTypes, name];
    setOccasionTypes(updated);
    setNewOccasionType("");
    try {
      await storage.set("dueces-occasion-types", JSON.stringify(updated));
    } catch (e) {}
  }

  async function removeOccasionType(name) {
    const updated = occasionTypes.filter(o => o !== name);
    setOccasionTypes(updated);
    try {
      await storage.set("dueces-occasion-types", JSON.stringify(updated));
    } catch (e) {}
  }

  async function setOccasionForDate(iso, occasionName) {
    const updated = { ...dateOccasions, [iso]: occasionName };
    if (!occasionName) delete updated[iso];
    setDateOccasions(updated);
    try {
      await storage.set("dueces-date-occasions", JSON.stringify(updated));
    } catch (e) {}
    setEditingDateOccasion(null);
  }

  async function saveUrl() {
    const trimmed = siteUrl.trim();
    if (!trimmed) return;
    try {
      await storage.set("dueces-site-url", trimmed);
      setSavedUrl(trimmed);
    } catch (e) {}
  }

  async function saveBooking(booking) {
    const updated = [...bookings, booking];
    setBookings(updated);
    try {
      await storage.set("dueces-bookings", JSON.stringify(updated));
    } catch (e) {}
  }

  async function persistBookings(updated) {
    setBookings(updated);
    try {
      await storage.set("dueces-bookings", JSON.stringify(updated));
    } catch (e) {}
  }

  function addItemToBooking(ref) {
    if (!newItem.name.trim()) return;
    const item = {
      id: Date.now().toString(),
      name: newItem.name.trim(),
      qty: Number(newItem.qty) || 1,
      price: Number(newItem.price) || 0,
    };
    const updated = bookings.map(b =>
      b.ref === ref ? { ...b, items: [...(b.items || []), item] } : b
    );
    persistBookings(updated);
    setNewItem({ name: "", qty: "1", price: "" });
    setSelectedMenuDrink("");
  }

  function selectMenuDrink(drinkId) {
    setSelectedMenuDrink(drinkId);
    const drink = drinkMenu.find(d => d.id === drinkId);
    if (drink) {
      setNewItem({ ...newItem, name: drink.name, price: String(drink.price) });
    }
  }

  function removeItemFromBooking(ref, itemId) {
    const updated = bookings.map(b =>
      b.ref === ref ? { ...b, items: (b.items || []).filter(it => it.id !== itemId) } : b
    );
    persistBookings(updated);
  }

  function toggleConfirmed(ref) {
    const updated = bookings.map(b => {
      if (b.ref !== ref) return b;
      if (b.confirmed) {
        return { ...b, confirmed: false, confirmCode: null };
      }
      const code = b.confirmCode || Math.random().toString(36).slice(2, 8).toUpperCase();
      return { ...b, confirmed: true, confirmCode: code };
    });
    persistBookings(updated);
  }

  function copyCode(code) {
    try {
      navigator.clipboard.writeText(code);
    } catch (e) {}
  }

  function cancelBooking(ref) {
    const updated = bookings.map(b =>
      b.ref === ref ? { ...b, status: "cancelled", cancelledAt: new Date().toISOString() } : b
    );
    persistBookings(updated);
  }

  function restoreBooking(ref) {
    const updated = bookings.map(b =>
      b.ref === ref ? { ...b, status: "active", cancelledAt: null } : b
    );
    persistBookings(updated);
  }

  function permanentlyDeleteBooking(ref) {
    const updated = bookings.filter(b => b.ref !== ref);
    persistBookings(updated);
    setConfirmDeleteRef(null);
  }

  function validate() {
    const e = {};
    if (!form.name.trim()) e.name = "Enter your name";
    if (!form.phone.trim() || !/^0\d{9}$/.test(form.phone.replace(/\s/g, "")))
      e.phone = "Enter a valid Ghanaian number (e.g. 0241234567)";
    if (!selectedDate) e.date = "Choose a date";
    if (!selectedTier) e.tier = "Choose a tier";
    if (!selectedArea) e.area = "Choose an area";
    return e;
  }

  function handleSubmit() {
    const e = validate();
    if (Object.keys(e).length > 0) { setErrors(e); return; }
    setStep("confirm");
  }

  async function confirmBooking() {
    setLoading(true);
    const ref = "DUE" + Date.now().toString().slice(-6);
    const code = Math.random().toString(36).slice(2, 8).toUpperCase();
    const booking = {
      ref,
      name: form.name.trim(),
      phone: form.phone.trim(),
      guests: form.guests,
      date: selectedDate,
      tier: selectedTier,
      area: selectedArea,
      notes: form.notes.trim(),
      time: new Date().toISOString(),
      items: [],
      confirmCode: code,
    };
    await saveBooking(booking);
    setSubmittedRef(ref);
    setSubmittedCode(code);
    setLoading(false);
    setStep("success");
  }

  function buildBookingMessage() {
    if (!tier || !selectedDate) return "";
    return `New Reservation Request\nName: ${form.name}\nPhone: ${form.phone}\nGuests: ${form.guests}\nDate: ${selectedDate.display}${selectedDate.holiday ? ` (${selectedDate.holiday})` : ""}\nTier: ${tier.name} (${tier.price})\nArea: ${selectedArea}\nRef: ${submittedRef}\nCode: ${submittedCode}${form.notes ? `\nNotes: ${form.notes}` : ""}`;
  }

  function reset() {
    setStep("home");
    setSelectedDate(null);
    setSelectedTier(null);
    setSelectedArea(null);
    setForm({ name: "", phone: "", guests: "2", notes: "" });
    setErrors({});
  }

  const tier = tiers.find((t) => t.name === selectedTier);

  return (
    <div style={{ minHeight: "100vh", background: "#0A0A0F", color: "#F0EAD6", fontFamily: "'Georgia', serif" }}>
      <header style={{
        borderBottom: "1px solid #1E1E2A",
        padding: "20px 24px",
        display: "flex",
        alignItems: "center",
        justifyContent: "space-between",
        position: "sticky",
        top: 0,
        background: "#0A0A0F",
        zIndex: 10,
      }}>
        <DuecesLogo />
        <div style={{ display: "flex", gap: 12 }}>
          {step !== "bookings" && (
            <button onClick={() => setStep("bookings")} style={ghostBtn}>View Bookings</button>
          )}
          {step !== "qr" && (
            <button onClick={() => setStep("qr")} style={ghostBtn}>QR Code</button>
          )}
          {step !== "admin" && step !== "adminLogin" && step !== "guestDirectory" && step !== "occasions" && step !== "history" && step !== "manageDates" && step !== "drinkMenu" && (
            <button onClick={() => setStep(isAdmin ? "admin" : "adminLogin")} style={ghostBtn}>Admin</button>
          )}
          {step !== "home" && step !== "success" && (
            <button onClick={reset} style={ghostBtn}>← Back</button>
          )}
        </div>
      </header>

      <main style={{ maxWidth: 680, margin: "0 auto", padding: "24px 16px 60px" }}>

        {step === "home" && (
          <>
            <div style={{
              background: "linear-gradient(135deg, #12121C 0%, #1A1025 100%)",
              border: "1px solid #1E1E2A",
              borderRadius: 16,
              padding: "40px 28px",
              marginBottom: 32,
              textAlign: "center",
            }}>
              <div style={{ fontSize: 11, letterSpacing: 5, color: "#C8A96E", textTransform: "uppercase", fontFamily: "sans-serif", marginBottom: 10 }}>Reserve Your Night</div>
              <h1 style={{ fontSize: 32, margin: "0 0 10px", lineHeight: 1.2 }}>Book Your Table<br />at Lounge Dueces</h1>
              <p style={{ color: "#A09880", fontSize: 15, margin: "0 0 28px", fontFamily: "sans-serif" }}>
                Weekends & public holidays. Secure your spot before it fills up.
              </p>
              <button onClick={() => setStep("form")} style={primaryBtn}>
                Reserve a Table
              </button>
            </div>

            <div style={{ marginBottom: 32 }}>
              <div style={sectionLabel}>Table Tiers</div>
              <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
                {tiers.map((t) => {
                  const limit = Number(t.maxTables) || 0;
                  const bookedCount = bookings.filter(b => b.tier === t.name && b.status !== "cancelled").length;
                  const isFull = limit > 0 && bookedCount >= limit;
                  return (
                    <div key={t.name} style={{
                      background: "#12121C",
                      border: `1px solid ${t.color}33`,
                      borderRadius: 12,
                      padding: "18px 20px",
                      display: "flex",
                      alignItems: "flex-start",
                      justifyContent: "space-between",
                      gap: 12,
                      opacity: isFull ? 0.6 : 1,
                    }}>
                      <div>
                        <div style={{ display: "flex", alignItems: "center", gap: 8, marginBottom: 8 }}>
                          <span style={{ fontSize: 11, background: t.color + "22", color: t.color, padding: "2px 8px", borderRadius: 20, letterSpacing: 2, textTransform: "uppercase", fontFamily: "sans-serif" }}>{t.name}</span>
                          {isFull && (
                            <span style={{ fontSize: 10, background: "#E05C5C22", color: "#E05C5C", padding: "2px 8px", borderRadius: 20, letterSpacing: 1, textTransform: "uppercase", fontFamily: "sans-serif" }}>Fully Booked</span>
                          )}
                        </div>
                        <ul style={{ margin: 0, padding: 0, listStyle: "none" }}>
                          {t.perks.map((p) => (
                            <li key={p} style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 3 }}>
                              <span style={{ color: t.color, marginRight: 6 }}>✦</span>{p}
                            </li>
                          ))}
                        </ul>
                      </div>
                      <div style={{ textAlign: "right", flexShrink: 0 }}>
                        <div style={{ fontSize: 18, fontWeight: "bold", color: t.color }}>{t.price}</div>
                      </div>
                    </div>
                  );
                })}
              </div>
            </div>

            <div>
              <div style={sectionLabel}>Upcoming Dates</div>
              <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                {dates.slice(0, 6).map((d) => (
                  <div key={d.iso} onClick={() => { setSelectedDate(d); setStep("form"); }} style={{
                    background: "#12121C",
                    border: "1px solid #1E1E2A",
                    borderRadius: 10,
                    padding: "14px 18px",
                    display: "flex",
                    justifyContent: "space-between",
                    alignItems: "center",
                    cursor: "pointer",
                  }}>
                    <div>
                      <div style={{ fontFamily: "sans-serif", fontSize: 14 }}>{d.display}</div>
                      {dateOccasions[d.iso] && <div style={{ fontSize: 11, color: "#D4AF37", fontFamily: "sans-serif", marginTop: 2 }}>🎉 {dateOccasions[d.iso]}</div>}
                      {d.holiday && <div style={{ fontSize: 11, color: "#C8A96E", fontFamily: "sans-serif", marginTop: 2 }}>🇬🇭 {d.holiday}</div>}
                    </div>
                    <div style={{ fontSize: 11, color: "#A09880", fontFamily: "sans-serif" }}>
                      {d.dayOfWeek === 5 ? "Friday" : d.dayOfWeek === 6 ? "Saturday" : "Sunday"}
                    </div>
                  </div>
                ))}
              </div>
            </div>
          </>
        )}

        {step === "form" && (
          <>
            <div style={sectionLabel}>Your Details</div>

            <div style={{ display: "flex", flexDirection: "column", gap: 14, marginBottom: 28 }}>
              <div>
                <label style={labelStyle}>Full Name</label>
                <input value={form.name} onChange={e => setForm({...form, name: e.target.value})} placeholder="e.g. Kofi Mensah" style={inputStyle} />
                {errors.name && <div style={errStyle}>{errors.name}</div>}
              </div>
              <div>
                <label style={labelStyle}>Phone Number</label>
                <input value={form.phone} onChange={e => setForm({...form, phone: e.target.value})} placeholder="e.g. 0241234567" style={inputStyle} />
                {errors.phone && <div style={errStyle}>{errors.phone}</div>}
              </div>
              <div>
                <label style={labelStyle}>Number of Guests</label>
                <select value={form.guests} onChange={e => setForm({...form, guests: e.target.value})} style={inputStyle}>
                  {["1","2","3","4","5","6","7","8","9","10+"].map(n => <option key={n} value={n}>{n}</option>)}
                </select>
              </div>
              <div>
                <label style={labelStyle}>Special Requests (optional)</label>
                <textarea value={form.notes} onChange={e => setForm({...form, notes: e.target.value})} placeholder="e.g. birthday setup, dietary needs..." style={{...inputStyle, height: 80, resize: "vertical"}} />
              </div>
            </div>

            <div style={sectionLabel}>Choose a Date</div>
            <div style={{ display: "flex", flexDirection: "column", gap: 8, marginBottom: 28 }}>
              {errors.date && <div style={errStyle}>{errors.date}</div>}
              {dates.map((d) => (
                <div key={d.iso} onClick={() => setSelectedDate(d)} style={{
                  background: selectedDate?.iso === d.iso ? "#1A1025" : "#12121C",
                  border: selectedDate?.iso === d.iso ? "1px solid #C8A96E" : "1px solid #1E1E2A",
                  borderRadius: 10,
                  padding: "12px 16px",
                  display: "flex",
                  justifyContent: "space-between",
                  alignItems: "center",
                  cursor: "pointer",
                }}>
                  <div>
                    <div style={{ fontFamily: "sans-serif", fontSize: 14 }}>{d.display}</div>
                    {dateOccasions[d.iso] && <div style={{ fontSize: 11, color: "#D4AF37", fontFamily: "sans-serif", marginTop: 2 }}>🎉 {dateOccasions[d.iso]}</div>}
                    {d.holiday && <div style={{ fontSize: 11, color: "#C8A96E", fontFamily: "sans-serif", marginTop: 2 }}>🇬🇭 {d.holiday}</div>}
                  </div>
                  {selectedDate?.iso === d.iso && <span style={{ color: "#C8A96E", fontSize: 18 }}>✓</span>}
                </div>
              ))}
            </div>

            <div style={sectionLabel}>Choose a Tier</div>
            {errors.tier && <div style={errStyle}>{errors.tier}</div>}
            <div style={{ display: "flex", flexDirection: "column", gap: 10, marginBottom: 32 }}>
              {tiers.map((t) => {
                const limit = Number(t.maxTables) || 0;
                const bookedCount = bookings.filter(b => b.tier === t.name && b.status !== "cancelled").length;
                const isFull = limit > 0 && bookedCount >= limit;
                return (
                  <div key={t.name} onClick={() => !isFull && setSelectedTier(t.name)} style={{
                    background: selectedTier === t.name ? "#1A1025" : "#12121C",
                    border: selectedTier === t.name ? `1px solid ${t.color}` : "1px solid #1E1E2A",
                    borderRadius: 12,
                    padding: "16px 18px",
                    cursor: isFull ? "not-allowed" : "pointer",
                    display: "flex",
                    justifyContent: "space-between",
                    alignItems: "center",
                    opacity: isFull ? 0.5 : 1,
                  }}>
                    <div>
                      <div style={{ fontSize: 13, color: t.color, letterSpacing: 2, textTransform: "uppercase", fontFamily: "sans-serif", marginBottom: 4 }}>{t.name}</div>
                      <div style={{ fontSize: 12, color: "#A09880", fontFamily: "sans-serif" }}>
                        {isFull ? "Fully booked — no tables left" : t.perks.slice(0, 2).join(" · ")}
                      </div>
                    </div>
                    <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                      {isFull ? (
                        <span style={{ fontSize: 11, background: "#E05C5C22", color: "#E05C5C", padding: "4px 10px", borderRadius: 20, fontFamily: "sans-serif", letterSpacing: 1, textTransform: "uppercase" }}>Fully Booked</span>
                      ) : (
                        <span style={{ fontSize: 16, fontWeight: "bold", color: t.color }}>{t.price}</span>
                      )}
                      {selectedTier === t.name && !isFull && <span style={{ color: t.color, fontSize: 18 }}>✓</span>}
                    </div>
                  </div>
                );
              })}
            </div>

            <div style={sectionLabel}>Choose Your Area</div>
            {errors.area && <div style={errStyle}>{errors.area}</div>}
            <div style={{ display: "flex", flexDirection: "column", gap: 10, marginBottom: 32 }}>
              {VENUE_AREAS.map((a) => (
                <div key={a.name} onClick={() => setSelectedArea(a.name)} style={{
                  background: selectedArea === a.name ? "#1A1025" : "#12121C",
                  border: selectedArea === a.name ? "1px solid #C8A96E" : "1px solid #1E1E2A",
                  borderRadius: 12,
                  padding: "16px 18px",
                  cursor: "pointer",
                }}>
                  <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start" }}>
                    <div style={{ fontSize: 14, fontFamily: "sans-serif", fontWeight: "bold" }}>{a.icon} {a.name}</div>
                    {selectedArea === a.name && <span style={{ color: "#C8A96E", fontSize: 18 }}>✓</span>}
                  </div>
                  <div style={{ fontSize: 12, color: "#A09880", fontFamily: "sans-serif", marginTop: 6, lineHeight: 1.5 }}>{a.description}</div>
                </div>
              ))}
            </div>

            <button onClick={handleSubmit} style={primaryBtn}>Review Reservation →</button>
          </>
        )}

        {step === "confirm" && tier && selectedDate && (
          <>
            <div style={sectionLabel}>Review Your Booking</div>
            <div style={{
              background: "#12121C",
              border: `1px solid ${tier.color}44`,
              borderRadius: 14,
              padding: "24px 20px",
              marginBottom: 24,
            }}>
              <Row label="Name" value={form.name} />
              <Row label="Phone" value={form.phone} />
              <Row label="Guests" value={form.guests} />
              <Row label="Date" value={selectedDate.display + (selectedDate.holiday ? ` · ${selectedDate.holiday}` : "")} />
              <Row label="Tier" value={`${tier.name} — ${tier.price}`} color={tier.color} />
              <Row label="Area" value={selectedArea} />
              {form.notes && <Row label="Notes" value={form.notes} />}
            </div>
            <p style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 24, lineHeight: 1.6 }}>
              Once submitted, your booking will be visible to all guests. You'll receive a reference number — show it to staff on arrival or call <strong style={{ color: "#C8A96E" }}>{CONTACT}</strong> to confirm.
            </p>
            <button onClick={confirmBooking} disabled={loading} style={{ ...primaryBtn, opacity: loading ? 0.6 : 1 }}>
              {loading ? "Confirming..." : "Confirm Booking"}
            </button>
          </>
        )}

        {step === "success" && tier && selectedDate && (
          <div style={{ textAlign: "center", paddingTop: 20 }}>
            <div style={{ fontSize: 52, marginBottom: 16 }}>🎉</div>
            <div style={{ fontSize: 11, letterSpacing: 4, color: "#C8A96E", textTransform: "uppercase", fontFamily: "sans-serif", marginBottom: 8 }}>Booking Confirmed</div>
            <h2 style={{ fontSize: 26, margin: "0 0 8px" }}>You're on the list!</h2>
            <div style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 28 }}>
              {selectedDate.display} · {tier.name} · {form.guests} guest{form.guests !== "1" ? "s" : ""}
            </div>
            <div style={{
              background: "#12121C",
              border: "1px solid #1E1E2A",
              borderRadius: 12,
              padding: "20px",
              marginBottom: 24,
            }}>
              <div style={{ fontSize: 11, color: "#A09880", fontFamily: "sans-serif", marginBottom: 6, letterSpacing: 2, textTransform: "uppercase" }}>Your Reference</div>
              <div style={{ fontSize: 28, fontWeight: "bold", letterSpacing: 4, color: "#C8A96E" }}>{submittedRef}</div>
            </div>
            <p style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 8, lineHeight: 1.6 }}>
              Show this reference at the door, or call us to confirm:
            </p>
            <a href={`tel:${CONTACT}`} style={{ fontSize: 20, color: "#C8A96E", fontFamily: "sans-serif", fontWeight: "bold", textDecoration: "none" }}>
              📞 {CONTACT}
            </a>

            <p style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", margin: "24px 0 12px", lineHeight: 1.6 }}>
              Help us confirm faster — send your booking details straight to the venue:
            </p>
            <div style={{ display: "flex", gap: 10, justifyContent: "center", flexWrap: "wrap" }}>
              <a
                href={`sms:${CONTACT}?body=${encodeURIComponent(buildBookingMessage())}`}
                style={{ ...ghostBtn, textDecoration: "none", display: "inline-block" }}
              >
                💬 Send via SMS
              </a>
              <a
                href={`https://wa.me/233${CONTACT.slice(1)}?text=${encodeURIComponent(buildBookingMessage())}`}
                target="_blank"
                rel="noopener noreferrer"
                style={{ ...ghostBtn, textDecoration: "none", display: "inline-block", color: "#7FBF7F", borderColor: "#7FBF7F44" }}
              >
                ✓ Send via WhatsApp
              </a>
            </div>

            <div style={{ marginTop: 32, display: "flex", gap: 12, justifyContent: "center", flexWrap: "wrap" }}>
              <button onClick={() => setStep("bookings")} style={ghostBtn}>See All Bookings</button>
              <button onClick={reset} style={primaryBtn}>Make Another Booking</button>
            </div>
          </div>
        )}

        {step === "bookings" && (
          <>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
              <div style={sectionLabel}>All Reservations</div>
              <button onClick={reset} style={ghostBtn}>+ New Booking</button>
            </div>
            {bookings.filter(b => b.status !== "cancelled").length === 0 ? (
              <div style={{ textAlign: "center", color: "#A09880", fontFamily: "sans-serif", paddingTop: 40 }}>
                <div style={{ fontSize: 40, marginBottom: 12 }}>🍾</div>
                No bookings yet. Be the first to reserve!
              </div>
            ) : (
              <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
                {[...bookings].filter(b => b.status !== "cancelled").reverse().map((b) => {
                  const t = tiers.find(t => t.name === b.tier);
                  return (
                    <div key={b.ref} style={{
                      background: "#12121C",
                      border: `1px solid ${t?.color || "#C8A96E"}33`,
                      borderRadius: 12,
                      padding: "16px 18px",
                    }}>
                      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 8 }}>
                        <div style={{ fontFamily: "sans-serif", fontWeight: "bold", fontSize: 15 }}>{b.name}</div>
                        <span style={{ fontSize: 10, background: (t?.color || "#C8A96E") + "22", color: t?.color || "#C8A96E", padding: "2px 8px", borderRadius: 20, letterSpacing: 2, textTransform: "uppercase", fontFamily: "sans-serif" }}>{b.tier}</span>
                      </div>
                      <div style={{ fontSize: 12, color: "#A09880", fontFamily: "sans-serif", lineHeight: 1.8 }}>
                        {b.date?.display}{b.date?.holiday ? ` · 🇬🇭 ${b.date.holiday}` : ""}<br />
                        {b.guests} guest{b.guests !== "1" ? "s" : ""}{b.area ? ` · ${b.area}` : ""} · Ref: <span style={{ color: "#C8A96E" }}>{b.ref}</span>
                      </div>
                    </div>
                  );
                })}
              </div>
            )}
          </>
        )}

        {step === "adminLogin" && (
          <>
            <div style={sectionLabel}>Admin Access</div>
            <p style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 20, lineHeight: 1.6 }}>
              Enter the admin PIN to view and manage all reservations.
            </p>
            <div style={{ marginBottom: 8 }}>
              <label style={labelStyle}>PIN</label>
              <input
                type="password"
                value={adminPin}
                onChange={e => setAdminPin(e.target.value)}
                onKeyDown={e => e.key === "Enter" && handleAdminLogin()}
                placeholder="••••••"
                style={inputStyle}
              />
              {adminError && <div style={errStyle}>{adminError}</div>}
            </div>
            <button onClick={handleAdminLogin} style={{ ...primaryBtn, marginTop: 16 }}>Log In</button>
          </>
        )}

        {step === "admin" && isAdmin && (
          <>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 6 }}>
              <div style={sectionLabel}>Admin Dashboard</div>
              <div style={{ display: "flex", gap: 10 }}>
                <button onClick={() => setStep("guestDirectory")} style={ghostBtn}>Guest Directory</button>
                <button onClick={() => setStep("occasions")} style={ghostBtn}>Occasions</button>
                <button onClick={() => setStep("history")} style={ghostBtn}>History</button>
                <button onClick={() => setStep("manageDates")} style={ghostBtn}>Manage Dates</button>
                <button onClick={() => setStep("drinkMenu")} style={ghostBtn}>Drink Menu</button>
                <button onClick={() => { setIsAdmin(false); setAdminPin(""); reset(); }} style={ghostBtn}>Log Out</button>
              </div>
            </div>

            <div style={{ display: "flex", gap: 10, marginBottom: 24, flexWrap: "wrap" }}>
              <StatCard label="Total Bookings" value={bookings.length} />
              {tiers.map(t => (
                <StatCard
                  key={t.name}
                  label={t.name}
                  value={bookings.filter(b => b.tier === t.name).length}
                  color={t.color}
                />
              ))}
            </div>

            <div style={{
              background: "#12121C",
              border: "1px solid #C8A96E44",
              borderRadius: 12,
              padding: "16px 18px",
              marginBottom: 24,
              display: "flex",
              justifyContent: "space-between",
              alignItems: "center",
            }}>
              <span style={{ fontFamily: "sans-serif", fontSize: 13, color: "#A09880" }}>Estimated Revenue</span>
              <span style={{ fontSize: 20, fontWeight: "bold", color: "#C8A96E" }}>
                GH₵{bookings.reduce((sum, b) => {
                  const t = tiers.find(t => t.name === b.tier);
                  return sum + (t ? t.amount : 0);
                }, 0).toLocaleString()}
              </span>
            </div>

            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 14 }}>
              <div style={sectionLabel}>Table Pricing</div>
              {tiersSaved && <span style={{ fontSize: 12, color: "#7FBF7F", fontFamily: "sans-serif" }}>✓ Saved</span>}
            </div>
            <div style={{ display: "flex", flexDirection: "column", gap: 10, marginBottom: 16 }}>
              {editTiers.map((t, i) => {
                const bookedCount = bookings.filter(b => b.tier === t.name && b.status !== "cancelled").length;
                const limit = Number(t.maxTables) || 0;
                return (
                  <div key={i} style={{
                    background: "#12121C",
                    border: `1px solid ${t.color}33`,
                    borderRadius: 12,
                    padding: "14px 16px",
                    display: "flex",
                    flexDirection: "column",
                    gap: 8,
                  }}>
                    <div style={{ display: "flex", gap: 10, alignItems: "center" }}>
                      <input
                        value={t.name}
                        onChange={e => updateTierField(i, "name", e.target.value)}
                        style={{ ...inputStyle, flex: 1, fontSize: 13 }}
                        placeholder="Tier name"
                      />
                      <div style={{ display: "flex", alignItems: "center", gap: 6, flex: 1 }}>
                        <span style={{ color: "#A09880", fontFamily: "sans-serif", fontSize: 13 }}>GH₵</span>
                        <input
                          type="number"
                          value={t.amount}
                          onChange={e => updateTierField(i, "amount", e.target.value)}
                          style={{ ...inputStyle, fontSize: 13 }}
                          placeholder="Amount"
                        />
                      </div>
                    </div>
                    <div style={{ display: "flex", gap: 10, alignItems: "center" }}>
                      <span style={{ fontFamily: "sans-serif", fontSize: 12, color: "#A09880", flex: 1 }}>Max tables (0 = unlimited)</span>
                      <input
                        type="number"
                        value={t.maxTables ?? 0}
                        onChange={e => updateTierField(i, "maxTables", e.target.value)}
                        style={{ ...inputStyle, fontSize: 13, width: 90 }}
                        placeholder="0"
                      />
                      {limit > 0 && (
                        <span style={{
                          fontSize: 11,
                          fontFamily: "sans-serif",
                          color: bookedCount >= limit ? "#E05C5C" : "#7FBF7F",
                          whiteSpace: "nowrap",
                        }}>
                          {bookedCount}/{limit} booked{bookedCount >= limit ? " · FULL" : ""}
                        </span>
                      )}
                    </div>
                  </div>
                );
              })}
            </div>
            <button onClick={saveTiers} style={{ ...primaryBtn, marginBottom: 32 }}>Save Prices</button>

            <div style={sectionLabel}>Active Reservations ({bookings.filter(b => b.status !== "cancelled").length})</div>
            {bookings.filter(b => b.status !== "cancelled").length === 0 ? (
              <div style={{ textAlign: "center", color: "#A09880", fontFamily: "sans-serif", paddingTop: 40 }}>
                No bookings yet.
              </div>
            ) : (
              <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
                {[...bookings].filter(b => b.status !== "cancelled").reverse().map((b) => {
                  const t = tiers.find(t => t.name === b.tier);
                  return (
                    <div key={b.ref} style={{
                      background: "#12121C",
                      border: `1px solid ${t?.color || "#C8A96E"}33`,
                      borderRadius: 12,
                      padding: "16px 18px",
                    }}>
                      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 8 }}>
                        <div>
                          <div style={{ fontFamily: "sans-serif", fontWeight: "bold", fontSize: 15 }}>{b.name}</div>
                          <a href={`tel:${b.phone}`} style={{ fontFamily: "sans-serif", fontSize: 12, color: "#C8A96E", textDecoration: "none", display: "inline-flex", alignItems: "center", gap: 4, marginTop: 2 }}>
                            📞 {b.phone}
                          </a>
                        </div>
                        <div style={{ display: "flex", gap: 6, alignItems: "center" }}>
                          {b.confirmed && (
                            <span style={{ fontSize: 10, background: "#7FBF7F22", color: "#7FBF7F", padding: "2px 8px", borderRadius: 20, letterSpacing: 1, textTransform: "uppercase", fontFamily: "sans-serif" }}>✓ Confirmed</span>
                          )}
                          <span style={{ fontSize: 10, background: (t?.color || "#C8A96E") + "22", color: t?.color || "#C8A96E", padding: "2px 8px", borderRadius: 20, letterSpacing: 2, textTransform: "uppercase", fontFamily: "sans-serif" }}>{b.tier}</span>
                        </div>
                      </div>
                      <div style={{ fontSize: 12, color: "#A09880", fontFamily: "sans-serif", lineHeight: 1.8 }}>
                        {b.date?.display}{b.date?.holiday ? ` · 🇬🇭 ${b.date.holiday}` : ""}<br />
                        {b.guests} guest{b.guests !== "1" ? "s" : ""}{b.area ? ` · ${b.area}` : ""} · Ref: <span style={{ color: "#C8A96E" }}>{b.ref}</span>
                        {b.notes && <><br />Note: {b.notes}</>}
                      </div>

                      <div style={{ display: "flex", gap: 8, alignItems: "center", marginTop: 10, flexWrap: "wrap" }}>
                        <button
                          onClick={() => toggleConfirmed(b.ref)}
                          style={{
                            ...ghostBtn,
                            fontSize: 12,
                            padding: "6px 12px",
                            color: b.confirmed ? "#A09880" : "#7FBF7F",
                            borderColor: b.confirmed ? "#1E1E2A" : "#7FBF7F44",
                          }}
                        >
                          {b.confirmed ? "Mark as Not Confirmed" : "✓ Mark as Confirmed"}
                        </button>

                        {b.confirmed && b.confirmCode && (
                          <div style={{
                            display: "flex",
                            alignItems: "center",
                            gap: 8,
                            background: "#7FBF7F11",
                            border: "1px solid #7FBF7F44",
                            borderRadius: 8,
                            padding: "6px 10px",
                          }}>
                            <span style={{ fontFamily: "sans-serif", fontSize: 12, color: "#A09880" }}>Code:</span>
                            <span style={{ fontFamily: "monospace", fontSize: 14, fontWeight: "bold", color: "#7FBF7F", letterSpacing: 2 }}>{b.confirmCode}</span>
                            <span
                              onClick={() => { copyCode(b.confirmCode); setCopiedRef(b.ref); setTimeout(() => setCopiedRef(null), 1500); }}
                              style={{ cursor: "pointer", fontSize: 12, color: "#C8A96E", fontFamily: "sans-serif" }}
                            >
                              {copiedRef === b.ref ? "✓ Copied" : "Copy"}
                            </span>
                          </div>
                        )}
                      </div>

                      {(b.items || []).length > 0 && (
                        <div style={{ marginTop: 10, paddingTop: 10, borderTop: "1px solid #1E1E2A" }}>
                          {b.items.map(it => (
                            <div key={it.id} style={{ display: "flex", justifyContent: "space-between", fontSize: 12, fontFamily: "sans-serif", color: "#F0EAD6", padding: "3px 0" }}>
                              <span>{it.qty}x {it.name}</span>
                              <span style={{ display: "flex", gap: 8, alignItems: "center" }}>
                                GH₵{(it.qty * it.price).toLocaleString()}
                                {editingItemsRef === b.ref && (
                                  <span onClick={() => removeItemFromBooking(b.ref, it.id)} style={{ color: "#E05C5C", cursor: "pointer" }}>✕</span>
                                )}
                              </span>
                            </div>
                          ))}
                          <div style={{ display: "flex", justifyContent: "space-between", fontSize: 12, fontFamily: "sans-serif", color: "#C8A96E", fontWeight: "bold", paddingTop: 6, marginTop: 4, borderTop: "1px solid #1E1E2A" }}>
                            <span>Items Total</span>
                            <span>GH₵{b.items.reduce((s, it) => s + it.qty * it.price, 0).toLocaleString()}</span>
                          </div>
                        </div>
                      )}

                      {editingItemsRef === b.ref ? (
                        <div style={{ marginTop: 10, paddingTop: 10, borderTop: "1px solid #1E1E2A" }}>
                          {drinkMenu.length > 0 && (
                            <select
                              value={selectedMenuDrink}
                              onChange={e => selectMenuDrink(e.target.value)}
                              style={{ ...inputStyle, fontSize: 12, marginBottom: 8 }}
                            >
                              <option value="">— Pick from drink menu —</option>
                              {drinkMenu.map(d => (
                                <option key={d.id} value={d.id}>{d.name} (GH₵{d.price.toLocaleString()})</option>
                              ))}
                            </select>
                          )}
                          <div style={{ display: "flex", gap: 6, flexWrap: "wrap" }}>
                            <input
                              value={newItem.name}
                              onChange={e => setNewItem({ ...newItem, name: e.target.value })}
                              placeholder="Item (e.g. Moet)"
                              style={{ ...inputStyle, flex: "2 1 100px", fontSize: 12, padding: "8px 10px" }}
                            />
                            <input
                              type="number"
                              value={newItem.qty}
                              onChange={e => setNewItem({ ...newItem, qty: e.target.value })}
                              placeholder="Qty"
                              style={{ ...inputStyle, flex: "1 1 50px", fontSize: 12, padding: "8px 10px" }}
                            />
                            <input
                              type="number"
                              value={newItem.price}
                              onChange={e => setNewItem({ ...newItem, price: e.target.value })}
                              placeholder="Price"
                              style={{ ...inputStyle, flex: "1 1 70px", fontSize: 12, padding: "8px 10px" }}
                            />
                            <button onClick={() => addItemToBooking(b.ref)} style={{ ...ghostBtn, padding: "8px 14px" }}>Add</button>
                            <button onClick={() => { setEditingItemsRef(null); setSelectedMenuDrink(""); }} style={{ ...ghostBtn, padding: "8px 14px" }}>Done</button>
                          </div>
                        </div>
                      ) : (
                        <div style={{ display: "flex", gap: 8, marginTop: 10 }}>
                          <button
                            onClick={() => { setEditingItemsRef(b.ref); setNewItem({ name: "", qty: "1", price: "" }); }}
                            style={{ ...ghostBtn, fontSize: 12, padding: "6px 12px" }}
                          >
                            + Add Item
                          </button>
                          <button
                            onClick={() => cancelBooking(b.ref)}
                            style={{ ...ghostBtn, fontSize: 12, padding: "6px 12px", color: "#E05C5C", borderColor: "#E05C5C44" }}
                          >
                            Cancel Booking
                          </button>
                        </div>
                      )}
                    </div>
                  );
                })}
              </div>
            )}
          </>
        )}

        {step === "history" && isAdmin && (
          <>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
              <div style={sectionLabel}>Booking History ({bookings.length})</div>
              <button onClick={() => setStep("admin")} style={ghostBtn}>← Dashboard</button>
            </div>

            <p style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 20, lineHeight: 1.6 }}>
              Every reservation ever made, including cancelled ones. Nothing is permanently deleted until you choose to.
            </p>

            {bookings.length === 0 ? (
              <div style={{ textAlign: "center", color: "#A09880", fontFamily: "sans-serif", paddingTop: 40 }}>
                No booking history yet.
              </div>
            ) : (
              <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
                {[...bookings].reverse().map((b) => {
                  const t = tiers.find(t => t.name === b.tier);
                  const cancelled = b.status === "cancelled";
                  return (
                    <div key={b.ref} style={{
                      background: "#12121C",
                      border: `1px solid ${cancelled ? "#E05C5C33" : (t?.color || "#C8A96E") + "33"}`,
                      borderRadius: 12,
                      padding: "16px 18px",
                      opacity: cancelled ? 0.7 : 1,
                    }}>
                      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 8 }}>
                        <div>
                          <div style={{ fontFamily: "sans-serif", fontWeight: "bold", fontSize: 15 }}>{b.name}</div>
                          <div style={{ fontFamily: "sans-serif", fontSize: 12, color: "#A09880" }}>{b.phone}</div>
                        </div>
                        <div style={{ display: "flex", gap: 6, alignItems: "center" }}>
                          {cancelled && (
                            <span style={{ fontSize: 10, background: "#E05C5C22", color: "#E05C5C", padding: "2px 8px", borderRadius: 20, letterSpacing: 1, textTransform: "uppercase", fontFamily: "sans-serif" }}>Cancelled</span>
                          )}
                          <span style={{ fontSize: 10, background: (t?.color || "#C8A96E") + "22", color: t?.color || "#C8A96E", padding: "2px 8px", borderRadius: 20, letterSpacing: 1, textTransform: "uppercase", fontFamily: "sans-serif" }}>{b.tier}</span>
                        </div>
                      </div>
                      <div style={{ fontSize: 12, color: "#A09880", fontFamily: "sans-serif", lineHeight: 1.8 }}>
                        {b.date?.display}{b.date?.holiday ? ` · 🇬🇭 ${b.date.holiday}` : ""}<br />
                        {b.guests} guest{b.guests !== "1" ? "s" : ""}{b.area ? ` · ${b.area}` : ""} · Ref: <span style={{ color: "#C8A96E" }}>{b.ref}</span>
                        {cancelled && b.cancelledAt && <><br />Cancelled: {new Date(b.cancelledAt).toLocaleString()}</>}
                      </div>
                      {cancelled && (
                        <div style={{ display: "flex", gap: 8, marginTop: 10, alignItems: "center", flexWrap: "wrap" }}>
                          <button
                            onClick={() => restoreBooking(b.ref)}
                            style={{ ...ghostBtn, fontSize: 12, padding: "6px 12px" }}
                          >
                            Restore Booking
                          </button>

                          {confirmDeleteRef === b.ref ? (
                            <>
                              <span style={{ fontSize: 12, color: "#E05C5C", fontFamily: "sans-serif" }}>Delete permanently?</span>
                              <button
                                onClick={() => permanentlyDeleteBooking(b.ref)}
                                style={{ ...ghostBtn, fontSize: 12, padding: "6px 12px", color: "#fff", background: "#E05C5C", borderColor: "#E05C5C" }}
                              >
                                Yes, Delete
                              </button>
                              <button
                                onClick={() => setConfirmDeleteRef(null)}
                                style={{ ...ghostBtn, fontSize: 12, padding: "6px 12px" }}
                              >
                                Cancel
                              </button>
                            </>
                          ) : (
                            <button
                              onClick={() => setConfirmDeleteRef(b.ref)}
                              style={{ ...ghostBtn, fontSize: 12, padding: "6px 12px", color: "#E05C5C", borderColor: "#E05C5C44" }}
                            >
                              Delete Permanently
                            </button>
                          )}
                        </div>
                      )}
                    </div>
                  );
                })}
              </div>
            )}
          </>
        )}

        {step === "drinkMenu" && isAdmin && (
          <>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
              <div style={sectionLabel}>Drink Menu</div>
              <button onClick={() => setStep("admin")} style={ghostBtn}>← Dashboard</button>
            </div>

            <p style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 20, lineHeight: 1.6 }}>
              Build your drink/bottle list with prices here once — then pick from it instantly when adding items to any reservation.
            </p>

            <div style={{ display: "flex", gap: 8, marginBottom: 20, flexWrap: "wrap" }}>
              <input
                value={newDrinkName}
                onChange={e => setNewDrinkName(e.target.value)}
                placeholder="Drink name (e.g. Moet & Chandon)"
                style={{ ...inputStyle, flex: "2 1 160px" }}
              />
              <div style={{ display: "flex", alignItems: "center", gap: 6, flex: "1 1 100px" }}>
                <span style={{ color: "#A09880", fontFamily: "sans-serif", fontSize: 13 }}>GH₵</span>
                <input
                  type="number"
                  value={newDrinkPrice}
                  onChange={e => setNewDrinkPrice(e.target.value)}
                  placeholder="Price"
                  style={inputStyle}
                />
              </div>
              <button onClick={addDrinkToMenu} style={{ ...ghostBtn, padding: "12px 18px" }}>Add to Menu</button>
            </div>

            {drinkMenu.length === 0 ? (
              <div style={{ textAlign: "center", color: "#A09880", fontFamily: "sans-serif", paddingTop: 30 }}>
                No drinks added yet. Build your menu above.
              </div>
            ) : (
              <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                {drinkMenu.map((d) => (
                  <div key={d.id} style={{
                    background: "#12121C",
                    border: "1px solid #1E1E2A",
                    borderRadius: 10,
                    padding: "12px 16px",
                    display: "flex",
                    justifyContent: "space-between",
                    alignItems: "center",
                  }}>
                    <span style={{ fontFamily: "sans-serif", fontSize: 14 }}>{d.name}</span>
                    <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
                      <span style={{ fontFamily: "sans-serif", fontSize: 14, color: "#C8A96E", fontWeight: "bold" }}>GH₵{d.price.toLocaleString()}</span>
                      <span onClick={() => removeDrinkFromMenu(d.id)} style={{ color: "#E05C5C", cursor: "pointer", fontSize: 13, fontFamily: "sans-serif" }}>Remove</span>
                    </div>
                  </div>
                ))}
              </div>
            )}
          </>
        )}

        {step === "manageDates" && isAdmin && (
          <>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
              <div style={sectionLabel}>Manage Dates</div>
              <button onClick={() => setStep("admin")} style={ghostBtn}>← Dashboard</button>
            </div>

            {/* Custom dates */}
            <div style={{ marginBottom: 32 }}>
              <div style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 12 }}>
                Add any specific date to the booking list — useful for special events that aren't a normal weekend or holiday.
              </div>
              <div style={{ display: "flex", gap: 8, marginBottom: 14 }}>
                <input
                  type="date"
                  value={newCustomDate}
                  onChange={e => setNewCustomDate(e.target.value)}
                  style={{ ...inputStyle, flex: 1 }}
                />
                <button onClick={addCustomDate} style={{ ...ghostBtn, padding: "12px 18px" }}>Add Date</button>
              </div>
              {customDates.length > 0 && (
                <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                  {customDates.map((iso) => {
                    const d = dates.find(x => x.iso === iso);
                    return (
                      <div key={iso} style={{
                        background: "#12121C",
                        border: "1px solid #1E1E2A",
                        borderRadius: 10,
                        padding: "10px 14px",
                        display: "flex",
                        justifyContent: "space-between",
                        alignItems: "center",
                      }}>
                        <span style={{ fontFamily: "sans-serif", fontSize: 13 }}>{d ? d.display : iso}</span>
                        <span onClick={() => removeCustomDate(iso)} style={{ color: "#E05C5C", cursor: "pointer", fontSize: 13, fontFamily: "sans-serif" }}>Remove</span>
                      </div>
                    );
                  })}
                </div>
              )}
            </div>

            {/* Holidays */}
            <div>
              <div style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 12 }}>
                Public holidays — edit this list anytime, no code changes needed (this replaces the old hardcoded list).
              </div>
              <div style={{ display: "flex", gap: 8, marginBottom: 14, flexWrap: "wrap" }}>
                <input
                  type="date"
                  value={newHolidayDate}
                  onChange={e => setNewHolidayDate(e.target.value)}
                  style={{ ...inputStyle, flex: "1 1 140px" }}
                />
                <input
                  value={newHolidayLabel}
                  onChange={e => setNewHolidayLabel(e.target.value)}
                  placeholder="Holiday name (e.g. Republic Day)"
                  style={{ ...inputStyle, flex: "2 1 180px" }}
                />
                <button onClick={addHoliday} style={{ ...ghostBtn, padding: "12px 18px" }}>Add</button>
              </div>
              <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                {holidays.sort((a, b) => a.date.localeCompare(b.date)).map((h) => (
                  <div key={h.date} style={{
                    background: "#12121C",
                    border: "1px solid #C8A96E33",
                    borderRadius: 10,
                    padding: "10px 14px",
                    display: "flex",
                    justifyContent: "space-between",
                    alignItems: "center",
                  }}>
                    <span style={{ fontFamily: "sans-serif", fontSize: 13 }}>
                      🇬🇭 {h.label} — <span style={{ color: "#A09880" }}>{h.date}</span>
                    </span>
                    <span onClick={() => removeHoliday(h.date)} style={{ color: "#E05C5C", cursor: "pointer", fontSize: 13, fontFamily: "sans-serif" }}>Remove</span>
                  </div>
                ))}
              </div>
            </div>
          </>
        )}

        {step === "occasions" && isAdmin && (
          <>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 20 }}>
              <div style={sectionLabel}>Occasions</div>
              <button onClick={() => setStep("admin")} style={ghostBtn}>← Dashboard</button>
            </div>

            <div style={{ marginBottom: 32 }}>
              <div style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 12 }}>
                Recurring occasion types — reusable names you can assign to any date.
              </div>
              <div style={{ display: "flex", flexWrap: "wrap", gap: 8, marginBottom: 14 }}>
                {occasionTypes.map((name) => (
                  <div key={name} style={{
                    background: "#12121C",
                    border: "1px solid #C8A96E44",
                    borderRadius: 20,
                    padding: "6px 12px",
                    display: "flex",
                    alignItems: "center",
                    gap: 8,
                    fontSize: 13,
                    fontFamily: "sans-serif",
                  }}>
                    <span>{name}</span>
                    <span onClick={() => removeOccasionType(name)} style={{ color: "#E05C5C", cursor: "pointer", fontSize: 12 }}>✕</span>
                  </div>
                ))}
              </div>
              <div style={{ display: "flex", gap: 8 }}>
                <input
                  value={newOccasionType}
                  onChange={e => setNewOccasionType(e.target.value)}
                  onKeyDown={e => e.key === "Enter" && addOccasionType()}
                  placeholder="New occasion type (e.g. Ladies Night)"
                  style={{ ...inputStyle, flex: 1 }}
                />
                <button onClick={addOccasionType} style={{ ...ghostBtn, padding: "12px 18px" }}>Add</button>
              </div>
            </div>

            <div>
              <div style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 12 }}>
                Assign an occasion name to an upcoming date.
              </div>
              <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                {dates.map((d) => (
                  <div key={d.iso} style={{
                    background: "#12121C",
                    border: "1px solid #1E1E2A",
                    borderRadius: 10,
                    padding: "12px 16px",
                  }}>
                    <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: editingDateOccasion === d.iso ? 10 : 0 }}>
                      <div>
                        <div style={{ fontFamily: "sans-serif", fontSize: 14 }}>{d.display}</div>
                        {dateOccasions[d.iso] && (
                          <div style={{ fontSize: 12, color: "#C8A96E", fontFamily: "sans-serif", marginTop: 2 }}>🎉 {dateOccasions[d.iso]}</div>
                        )}
                        {d.holiday && <div style={{ fontSize: 11, color: "#A09880", fontFamily: "sans-serif", marginTop: 2 }}>🇬🇭 {d.holiday}</div>}
                      </div>
                      <button
                        onClick={() => setEditingDateOccasion(editingDateOccasion === d.iso ? null : d.iso)}
                        style={{ ...ghostBtn, fontSize: 12, padding: "6px 12px" }}
                      >
                        {dateOccasions[d.iso] ? "Edit" : "+ Name It"}
                      </button>
                    </div>

                    {editingDateOccasion === d.iso && (
                      <div style={{ display: "flex", flexWrap: "wrap", gap: 6 }}>
                        {occasionTypes.map((name) => (
                          <span
                            key={name}
                            onClick={() => setOccasionForDate(d.iso, name)}
                            style={{
                              background: "#1A1025",
                              border: "1px solid #C8A96E44",
                              borderRadius: 20,
                              padding: "5px 12px",
                              fontSize: 12,
                              fontFamily: "sans-serif",
                              cursor: "pointer",
                            }}
                          >
                            {name}
                          </span>
                        ))}
                        {dateOccasions[d.iso] && (
                          <span
                            onClick={() => setOccasionForDate(d.iso, "")}
                            style={{
                              background: "transparent",
                              border: "1px solid #E05C5C44",
                              color: "#E05C5C",
                              borderRadius: 20,
                              padding: "5px 12px",
                              fontSize: 12,
                              fontFamily: "sans-serif",
                              cursor: "pointer",
                            }}
                          >
                            Clear
                          </span>
                        )}
                      </div>
                    )}
                  </div>
                ))}
              </div>
            </div>
          </>
        )}

        {step === "guestDirectory" && isAdmin && (
          <>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 16 }}>
              <div style={sectionLabel}>Guest Directory</div>
              <button onClick={() => setStep("admin")} style={ghostBtn}>← Dashboard</button>
            </div>

            <input
              value={guestSearch}
              onChange={e => setGuestSearch(e.target.value)}
              placeholder="Search by name or phone..."
              style={{ ...inputStyle, marginBottom: 20 }}
            />

            {(() => {
              const seen = new Map();
              [...bookings].reverse().forEach(b => {
                if (!seen.has(b.phone)) seen.set(b.phone, b);
              });
              let guests = Array.from(seen.values());

              const q = guestSearch.trim().toLowerCase();
              if (q) {
                guests = guests.filter(g =>
                  g.name.toLowerCase().includes(q) || g.phone.includes(q)
                );
              }

              guests.sort((a, b) => a.name.localeCompare(b.name));

              if (guests.length === 0) {
                return (
                  <div style={{ textAlign: "center", color: "#A09880", fontFamily: "sans-serif", paddingTop: 40 }}>
                    {bookings.length === 0 ? "No guests yet." : "No matches found."}
                  </div>
                );
              }

              return (
                <div style={{ display: "flex", flexDirection: "column", gap: 8 }}>
                  {guests.map((g) => (
                    <div key={g.phone} style={{
                      background: "#12121C",
                      border: "1px solid #1E1E2A",
                      borderRadius: 10,
                      padding: "14px 16px",
                      display: "flex",
                      justifyContent: "space-between",
                      alignItems: "center",
                    }}>
                      <div>
                        <div style={{ fontFamily: "sans-serif", fontWeight: "bold", fontSize: 14 }}>{g.name}</div>
                        <div style={{ fontFamily: "sans-serif", fontSize: 12, color: "#A09880", marginTop: 2 }}>Last booking: {g.date?.display}</div>
                      </div>
                      <a href={`tel:${g.phone}`} style={{ color: "#C8A96E", fontFamily: "sans-serif", fontSize: 14, textDecoration: "none", fontWeight: "bold" }}>
                        📞 {g.phone}
                      </a>
                    </div>
                  ))}
                </div>
              );
            })()}
          </>
        )}

        {step === "qr" && (
          <>
            <div style={sectionLabel}>Site QR Code</div>
            <p style={{ fontSize: 13, color: "#A09880", fontFamily: "sans-serif", marginBottom: 20, lineHeight: 1.6 }}>
              Paste the real, published URL for this site once you have one. The QR code below will update to point there — print it or share it so guests can scan straight to booking.
            </p>

            <div style={{ marginBottom: 20 }}>
              <label style={labelStyle}>Site URL</label>
              <input
                value={siteUrl}
                onChange={e => setSiteUrl(e.target.value)}
                placeholder="https://your-published-site-url.com"
                style={inputStyle}
              />
            </div>
            <button onClick={saveUrl} style={{ ...primaryBtn, marginBottom: 32 }}>Generate QR Code</button>

            <div style={{ textAlign: "center" }}>
              {savedUrl ? (
                <>
                  <div style={{
                    background: "#fff",
                    display: "inline-block",
                    padding: 16,
                    borderRadius: 12,
                    marginBottom: 16,
                  }}>
                    <img
                      src={`https://api.qrserver.com/v1/create-qr-code/?size=240x240&data=${encodeURIComponent(savedUrl)}`}
                      alt="QR code linking to reservation site"
                      width={240}
                      height={240}
                      style={{ display: "block" }}
                    />
                  </div>
                  <div style={{ fontSize: 12, color: "#A09880", fontFamily: "sans-serif", wordBreak: "break-all" }}>{savedUrl}</div>
                </>
              ) : (
                <div style={{
                  border: "1px dashed #1E1E2A",
                  borderRadius: 12,
                  padding: "50px 20px",
                  color: "#A09880",
                  fontFamily: "sans-serif",
                  fontSize: 13,
                }}>
                  No URL set yet — enter one above to generate a scannable QR code.
                </div>
              )}
            </div>
          </>
        )}
      </main>
    </div>
  );
}

function DuecesLogo() {
  return (
    <div style={{ display: "flex", flexDirection: "column", lineHeight: 1 }}>
      <div style={{
        fontSize: 11,
        letterSpacing: 6,
        fontFamily: "sans-serif",
        fontWeight: 600,
        color: "#F0EAD6",
        marginBottom: 2,
      }}>
        LOUNGE
      </div>
      <div style={{ display: "flex", alignItems: "center" }}>
        <span style={{ fontSize: 26, fontWeight: 800, letterSpacing: 0, fontFamily: "Georgia, serif" }}>D</span>
        <svg width="22" height="28" viewBox="0 0 40 50" style={{ margin: "0 1px" }}>
          <defs>
            <linearGradient id="neonGrad" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" stopColor="#00E5FF" />
              <stop offset="35%" stopColor="#FF2E9A" />
              <stop offset="70%" stopColor="#9B6FD4" />
              <stop offset="100%" stopColor="#FFC93C" />
            </linearGradient>
          </defs>
          <path
            d="M10 50 L10 22 Q10 18 13 18 Q16 18 16 22 L16 8 Q16 4 19 4 Q22 4 22 8 L22 20 L24 20 L24 6 Q24 2 27 2 Q30 2 30 6 L30 22 Q33 22 33 26 L33 50 Z"
            fill="url(#neonGrad)"
            stroke="#F0EAD6"
            strokeWidth="1.5"
          />
        </svg>
        <span style={{ fontSize: 26, fontWeight: 800, letterSpacing: 0, fontFamily: "Georgia, serif" }}>ECES</span>
      </div>
      <div style={{
        fontSize: 9,
        letterSpacing: 3,
        fontFamily: "sans-serif",
        color: "#A09880",
        marginTop: 3,
        textTransform: "uppercase",
      }}>
        Tema Community 2
      </div>
    </div>
  );
}

function StatCard({ label, value, color }) {
  return (
    <div style={{
      background: "#12121C",
      border: `1px solid ${(color || "#C8A96E")}33`,
      borderRadius: 10,
      padding: "12px 16px",
      flex: "1 1 100px",
      minWidth: 90,
    }}>
      <div style={{ fontSize: 22, fontWeight: "bold", color: color || "#F0EAD6" }}>{value}</div>
      <div style={{ fontSize: 11, color: "#A09880", fontFamily: "sans-serif", marginTop: 2 }}>{label}</div>
    </div>
  );
}

function Row({ label, value, color }) {
  return (
    <div style={{ display: "flex", justifyContent: "space-between", padding: "8px 0", borderBottom: "1px solid #1E1E2A", fontFamily: "sans-serif", fontSize: 13 }}>
      <span style={{ color: "#A09880" }}>{label}</span>
      <span style={{ color: color || "#F0EAD6", textAlign: "right", maxWidth: "60%" }}>{value}</span>
    </div>
  );
}

const primaryBtn = {
  background: "linear-gradient(135deg, #C8A96E, #D4AF37)",
  color: "#0A0A0F",
  border: "none",
  borderRadius: 8,
  padding: "14px 28px",
  fontSize: 14,
  fontWeight: "bold",
  cursor: "pointer",
  width: "100%",
  fontFamily: "sans-serif",
  letterSpacing: 1,
};

const ghostBtn = {
  background: "transparent",
  color: "#C8A96E",
  border: "1px solid #C8A96E44",
  borderRadius: 8,
  padding: "10px 18px",
  fontSize: 13,
  cursor: "pointer",
  fontFamily: "sans-serif",
};

const sectionLabel = {
  fontSize: 10,
  letterSpacing: 4,
  color: "#C8A96E",
  textTransform: "uppercase",
  fontFamily: "sans-serif",
  marginBottom: 14,
};

const labelStyle = {
  display: "block",
  fontSize: 11,
  letterSpacing: 2,
  color: "#A09880",
  textTransform: "uppercase",
  fontFamily: "sans-serif",
  marginBottom: 6,
};

const inputStyle = {
  width: "100%",
  background: "#12121C",
  border: "1px solid #1E1E2A",
  borderRadius: 8,
  padding: "12px 14px",
  color: "#F0EAD6",
  fontFamily: "sans-serif",
  fontSize: 14,
  boxSizing: "border-box",
};

const errStyle = {
  color: "#E05C5C",
  fontSize: 12,
  fontFamily: "sans-serif",
  marginTop: 4,
};

