<div align="center">

# ⚡ AmpPark
### **Smart EV Charging Station Locator & Slot Booking Platform**

*An interactive geospatial web application that helps Electric Vehicle (EV) drivers discover nearby charging stations, reserve charging slots in advance, generate downloadable payment receipts, and get instant support via **AmpBot**.*

<p>
  <a href="https://bhoomika-modagi.github.io/amp-park/">
    <img src="https://img.shields.io/badge/Live_Demo-Launch_AmpPark-10B981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Leaflet.js-OpenStreetMap-199900?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet.js" />
</p>

[🌐 Live App](https://bhoomika-modagi.github.io/amp-park/) • [✨ Core Features](#-core-features) • [🏗️ Architecture](#%EF%B8%8F-layered-architecture) • [📂 Project Structure](#-project-structure) • [🚀 Quick Start](#-quick-start)

</div>

---

### ✨ Core Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🗺️ Geospatial Discovery & Booking</h3>
      <ul>
        <li><b>Interactive Station Map:</b> Real-time EV station markers powered by <b>Leaflet.js</b> and <b>OpenStreetMap</b>.</li>
        <li><b>Smart Search & Filters:</b> Filter nearby stations by availability, connector type, and distance.</li>
        <li><b>Advance Slot Reservation:</b> Select preferred charging time slots to eliminate station wait times.</li>
        <li><b>Booking History:</b> Track active, upcoming, and completed charging sessions in one dashboard.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>💳 Payments, Rewards & AI Assistant</h3>
      <ul>
        <li><b>Simulated Checkout & Receipts:</b> Complete mock payments and generate downloadable digital receipts.</li>
        <li><b>AmpBot Chat Assistant:</b> Built-in conversational assistant for station queries, booking guidance, and FAQs.</li>
        <li><b>EV Driver Profile & Rewards:</b> Manage user preferences and earn loyalty reward points per booking.</li>
        <li><b>Responsive PWA Experience:</b> Mobile-first interface with client-side persistence via <code>localStorage</code>.</li>
      </ul>
    </td>
  </tr>
</table>

---

### 🏗️ Layered Architecture

<pre>
┌────────────────────────────────────────────────────────────────┐
│  Presentation & UI Layer   │  Responsive HTML5, CSS3 &amp; PWA UI  │
├────────────────────────────────────────────────────────────────┤
│  Mapping &amp; Geospatial      │  Leaflet.js + OpenStreetMap API   │
├────────────────────────────────────────────────────────────────┤
│  Business Logic Layer      │  Slot Booking, AmpBot &amp; Rewards   │
├────────────────────────────────────────────────────────────────┤
│  Client Persistence Layer  │  Browser LocalStorage State Engine│
└────────────────────────────────────────────────────────────────┘
</pre>

---

### 📂 Project Structure

<pre>
amp-park/
├── index.html                  # Main single-page application entry point
├── docs/                       # Technical documentation &amp; presentation deck
│   ├── Project Report          # Detailed architecture &amp; system design report
│   └── Project Presentation    # Project overview slides
└── README.md                   # Project documentation
</pre>

---

### 🚀 Quick Start

#### Option 1: Try the Live Deployment
Open **[https://bhoomika-modagi.github.io/amp-park/](https://bhoomika-modagi.github.io/amp-park/)** directly in any desktop or mobile browser.

#### Option 2: Run Locally
<pre>
git clone https://github.com/bhoomika-modagi/amp-park.git
cd amp-park
python3 -m http.server 8080
</pre>
Visit **`http://localhost:8080`** in your browser.

---

### 🔮 Roadmap & Future Enhancements

- [ ] **Full-Stack Backend & Database:** Migrate from `localStorage` to a Node.js / Spring Boot REST API backed by MySQL or MongoDB.
- [ ] **Live OCPP Telemetry:** Real-time IoT charger status, kWh consumption tracking, and dynamic pricing.
- [ ] **Payment Gateway & Alerts:** Razorpay/Stripe checkout integration with push/SMS charging completion alerts.

---

<div align="center">

### 👩‍💻 Built by **Bhoomika Modagi**
*Final-Year B.E. Computer Science & Engineering (2027) • Akshaya Institute of Technology, Tumkuru*

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/bhoomika-modagi)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bhoomika-modagi)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:bhoomikamodagi26@gmail.com)

</div>
