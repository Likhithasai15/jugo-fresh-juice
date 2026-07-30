# 🍊 Jugo Fresh Juices

A modern, high-performance web application for **Jugo Fresh Juices** located in Morampudi, Rajamahendravaram. Built with Vite, JavaScript, HTML5, and CSS3.

## 🚀 Features

- **Interactive Menu & Category Filtering**: Fresh Juices, Soft Milkshakes, Thick Shakes, Mocktails, Falooda, and Ice Creams.
- **Dynamic Pricing & Customization**: Select variant options (e.g. Regular, With Ice Cream, Pure) with real-time price updates.
- **Cart Management & Persistence**: Interactive cart drawer with item quantity controls, special instructions, and localized localStorage auto-save.
- **WhatsApp Pre-Ordering**: Direct pre-order integration via WhatsApp with formatted order details.
- **Google Customer Reviews & Star Ratings**: Live customer feedback display.
- **Fully Responsive & Accessible**: Optimized for mobile, tablet, and desktop devices.
- **Vercel & Static Hosting Ready**: Configured with `public/images/` and single-page routing rules (`vercel.json`).

---

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, Modern JavaScript (ES Modules), Vite 6
- **Deployment Platform**: Vercel / Netlify / GitHub Pages
- **Icons & Styling**: Custom SVG Favicon, Custom CSS Variables, Google Fonts (Poppins & Inter)

---

## 📁 Directory Structure

```text
jugo-fresh-juices/
├── public/
│   ├── favicon.svg          # Custom fresh juice SVG favicon
│   └── images/              # All 30 high-resolution menu & hero images
├── src/
│   ├── script.js            # Main application logic & menu dataset
│   ├── style.css            # Responsive CSS stylesheet & design tokens
│   ├── App.tsx              # React entry component stub
│   ├── index.css            # Global CSS styles
│   └── main.tsx             # Main React entry point
├── index.html               # Main HTML entry document
├── vercel.json              # Vercel rewrite configuration
├── vite.config.ts           # Vite configuration
├── package.json             # NPM dependencies & build scripts
└── README.md                # Project documentation
```

---

## 💻 Local Development Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/jugo-fresh-juices.git
   cd jugo-fresh-juices
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

4. **Build for production**:
   ```bash
   npm run build
   ```
   The compiled static bundle will be generated in the `dist/` directory.

---

## 🌐 Deploying to Vercel

1. Push your code to a GitHub repository.
2. Log in to [Vercel](https://vercel.com) and click **"Add New Project"**.
3. Import your GitHub repository.
4. Keep the default build settings:
   - **Framework Preset**: Vite
   - **Build Command**: `npm run build`
   - **Output Directory**: `dist`
5. Click **Deploy**. Vercel will automatically build and publish your site!

---

## 📄 License

This project is licensed under the Apache 2.0 License.
