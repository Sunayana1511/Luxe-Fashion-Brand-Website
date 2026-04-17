Website Link : https://powerful-silver-jbjicgxiam.edgeone.app/



MAISON LUXE — Redefining Power Dressing
A high-end, responsive e-commerce landing page prototype designed for the "Quiet Luxury" market. This project demonstrates a seamless integration of minimalist aesthetic design with functional JavaScript-driven features.

💎 Project Overview
Maison Luxe is a single-page application (SPA) style interface that prioritizes speed, elegance, and user experience. It features a curated collection of luxury apparel with real-time searching, filtering, and a fully functional shopping cart system.

Key Features

Dynamic Product Engine: Products are rendered via JavaScript from a data object, allowing for easy inventory updates.

Real-Time Search & Filter: Instant UI updates based on category selection or keyword input.

Interactive Cart Drawer: A slide-out "Bag" that handles item quantities, totals, and state management.

Luxury UI/UX: * Dark/Light Mode: Seamless theme switching via CSS Variables.

Micro-Interactions: Fade-in-on-scroll animations using the Intersection Observer API.

Mobile-First Design: Fully responsive layout with a custom hamburger menu.

Performance Optimized: Zero dependencies (Vanilla JS) and optimized image handling with placeholders.

🛠️ Technical Stack
Layer	Technology
Markup	HTML5 (Semantic)
Styling	CSS3 (Custom Properties & Flex/Grid)
Logic	Vanilla JavaScript (ES6+)
Icons	FontAwesome 6
Typography	Google Fonts (Playfair Display & Poppins)
🚀 Getting Started
To view the project locally, no build step or installation is required:

Clone the repository:

Bash
git clone https://github.com/yourusername/maison-luxe.git
Open the file:
Simply open index.html in any modern web browser.

📂 Project Structure
Plaintext
├── index.html        # Main entry point (HTML, CSS, and JS)
├── README.md         # Project documentation
└── [External Assets]
    ├── Google Fonts  # Playfair Display & Poppins
    └── FontAwesome   # UI Icons
⚙️ How It Works
The Data Model

The application uses a centralized products array. Each product is an object containing metadata:

JavaScript
{ 
  id: 1, 
  name: "Obsidian Evening Gown", 
  cat: "dresses", 
  price: 154000, 
  img: "...", 
  sizes: ["XS", "S", "M", "L"] 
}
The Cart Logic

Calculations are handled dynamically to ensure the UI stays in sync with the user's bag.

Quantity Management: If a user adds the same item/size twice, the qty property increments rather than creating a duplicate entry.

Total Calculation:

Total Price=∑(item.price×item.qty)
🎨 Customization
Changing the Theme

Colors are managed via CSS variables at the :root. You can modify the brand feel by changing these values:

CSS
:root {
  --gold: #c9a96e;
  --beige: #f5f0e8;
  --black: #0a0a0a;
}
📜 License
This project is open-source and available under the MIT License.

✍️ Author
Sunayana Sinha Front-End Developer & UI Designer 
