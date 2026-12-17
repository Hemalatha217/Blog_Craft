# ✍️ BlogCraft

A modern, responsive blog website built with **React** and **Vite**.

## ✨ Features

- **Featured Hero Post** to highlight top articles
- **Search & Category Filtering** (`All`, `Tech`, `AI & ML`, `Lifestyle`, `Design`)
- **Full Article Reader Modal** with reading time, likes, and live comments
- **Write a Post Modal** to publish new articles directly to the feed
- **Dark / Light Mode** toggle
- **Newsletter Subscription** footer

## 🛠️ Tech Stack

- **Frontend:** React (JSX)
- **Build Tool:** Vite
- **Linting:** ESLint

## 📁 Project Structure

```text
BlogCraft/
├── public/
│   └── favicon.svg
├── src/
│   └── main.jsx
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
├── package-lock.json
├── README.md
└── vite.config.js
```

## 🚀 Getting Started

Follow these steps to run **BlogCraft** locally on your machine.

### Prerequisites

Make sure you have the following installed:
- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- **npm** (included with Node.js)
- [Git](https://git-scm.com/)

### Installation & Setup

1. **Clone the repository (if pulling from GitHub):**
   ```bash
   git clone [https://github.com/your-username/blogcraft.git](https://github.com/your-username/blogcraft.git)
   ```

2. **Navigate into the project folder:**
   ```bash
   cd BlogCraft
   ```

3. **Install dependencies:**
   ```bash
   npm install
   ```

4. **Start the development server:**
   ```bash
   npm run dev
   ```
   Open the local URL shown in your terminal (usually `http://localhost:5173`) to view the app.

### Build for Production

To create an optimized production build:
```bash
npm run build
```

To preview the production build locally:
```bash
npm run preview
```

## 📝 Usage

- Click on any article card to open the full reader view, like the post, or leave a comment.
- Use the search bar and category tabs to filter posts in real time.
- Click **Write a Post** to create and publish a new article directly into the feed.
- Use the theme toggle in the navigation bar to switch between light and dark modes.

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository, create a new branch, and submit a pull request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).