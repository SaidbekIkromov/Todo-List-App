# 📝 Todo List App

A beautiful, modern Todo List application built with React and Tailwind CSS, featuring a stunning glassmorphism design with an animated gradient background.

![React](https://img.shields.io/badge/React-18.2.0-blue)
![Vite](https://img.shields.io/badge/Vite-5.0.8-purple)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4.0-cyan)

## ✨ Features

- **➕ Add Tasks** - Quickly add new todos with an intuitive input field and button
- **📋 List Tasks** - View all your active tasks in a clean, organized list
- **✅ Complete Tasks** - Click on any task to mark it as complete (strikethrough effect)
- **🗑️ Delete Tasks** - Remove tasks with a single click using the trash icon
- **💾 Auto-Save** - All tasks are automatically saved to localStorage and persist across page refreshes
- **🎨 Glassmorphism Design** - Beautiful frosted glass effect with backdrop blur
- **🌈 Animated Gradient** - Stunning purple/blue/pink gradient background with smooth animation
- **📱 Fully Responsive** - Works perfectly on mobile, tablet, and desktop devices

## 🛠️ Tech Stack

- **React 18.2.0** - Modern UI library
- **Vite 5.0.8** - Fast build tool and dev server
- **Tailwind CSS 3.4.0** - Utility-first CSS framework
- **PostCSS** - CSS processing
- **localStorage** - Client-side data persistence

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository or navigate to the project directory:
   ```bash
   cd "To-do List"
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and visit the URL shown in the terminal (usually `http://localhost:5173`)

### Build for Production

To create a production build:

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

To preview the production build locally:

```bash
npm run preview
```

## 📁 Project Structure

```
To-do List/
├── src/
│   ├── App.jsx          # Main Todo List component
│   ├── main.jsx         # React entry point
│   └── index.css        # Global styles and gradient background
├── index.html           # HTML entry point
├── package.json         # Dependencies and scripts
├── vite.config.js       # Vite configuration
├── tailwind.config.js   # Tailwind CSS configuration
├── postcss.config.js    # PostCSS configuration
└── README.md           # This file
```

## 🎯 Usage

1. **Adding a Task**: Type your task in the input field and click the "+" button or press Enter
2. **Completing a Task**: Click on the task text to toggle completion (strikethrough effect)
3. **Deleting a Task**: Click the trash icon button to remove a task permanently
4. **Persistence**: All tasks are automatically saved and will persist even after closing the browser

## 🎨 Design Features

- **Glassmorphism**: Semi-transparent white container with backdrop blur effect
- **Gradient Background**: Animated purple → blue → pink gradient that smoothly transitions
- **Smooth Animations**: Hover effects and transitions for better user experience
- **Responsive Layout**: Adapts beautifully to all screen sizes

## 📝 Code Features

- Clean, simple, and well-commented code
- React Hooks (useState, useEffect) for state management
- localStorage integration for data persistence
- Keyboard support (Enter key to add tasks)
- Accessible design with proper ARIA labels

## 🤝 Contributing

This is a portfolio project. Feel free to fork and modify as needed!

## 📄 License

This project is open source and available for educational purposes.

---

**Made with ❤️ using React + Vite + Tailwind CSS**

