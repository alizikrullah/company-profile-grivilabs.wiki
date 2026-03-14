# Phase 1: Setup Awal

## 1. Inisialisasi Project
```bash
npm create vite@latest company-profile-grivilabs -- --template react-ts
cd company-profile-grivilabs
npm install
```

## 2. Install dan Konfigurasi Tailwind CSS v4
```bash
npm install tailwindcss @tailwindcss/vite
```

`vite.config.ts`
```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),
  ],
})
```

`index.css`
```css
@import "tailwindcss";

@theme {
  --font-montserrat: 'Montserrat', sans-serif;
  --font-inter: 'Inter', sans-serif;
}
```

## 3. Setup Font Montserrat dan Inter

`index.html`
```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Montserrat:wght@400;700;900&display=swap" rel="stylesheet">
```

## 4. Inisialisasi shadcn/ui
```bash
npx shadcn@latest init
```

- Style: New York
- Tema warna: belum ditentukan, dibahas di Phase 2

## 5. Install React Router DOM
```bash
npm install react-router-dom
```

## 6. Struktur Folder
```
src/
├── pages/
├── components/
│   ├── ui/
│   └── layout/
├── store/
└── lib/
```

## 7. Konfigurasi React Router DOM

`main.tsx`
```tsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import { BrowserRouter } from 'react-router-dom'
import './index.css'
import App from './App.tsx'

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
)
```

## 8. Placeholder Pages

`src/pages/Home.tsx`
```tsx
const Home = () => {
  return <div>Home Page</div>
}
export default Home
```

`src/pages/About.tsx`
```tsx
const About = () => {
  return <div>About Page</div>
}
export default About
```

`src/pages/Services.tsx`
```tsx
const Services = () => {
  return <div>Services Page</div>
}
export default Services
```

`src/pages/Teams.tsx`
```tsx
const Teams = () => {
  return <div>Teams Page</div>
}
export default Teams
```

`src/pages/BlogList.tsx`
```tsx
const BlogList = () => {
  return <div>Blog List Page</div>
}
export default BlogList
```

`src/pages/CreateBlog.tsx`
```tsx
const CreateBlog = () => {
  return <div>Create Blog Page</div>
}
export default CreateBlog
```

`src/pages/Login.tsx`
```tsx
const Login = () => {
  return <div>Login Page</div>
}
export default Login
```

## 9. Navbar

`src/components/layout/Navbar.tsx`
```tsx
import { Link } from 'react-router-dom'

const Navbar = () => {
  return (
    <nav>
      <Link to="/">Home</Link>
      <Link to="/about">About</Link>
      <Link to="/services">Services</Link>
      <Link to="/teams">Teams</Link>
      <Link to="/blog">Blog</Link>
      <Link to="/login">Login</Link>
    </nav>
  )
}
export default Navbar
```

## 10. Footer

`src/components/layout/Footer.tsx`
```tsx
const Footer = () => {
  return (
    <footer>
      <p>© 2026 GriviLabs. All rights reserved.</p>
    </footer>
  )
}
export default Footer
```

## 11. App.tsx

`src/App.tsx`
```tsx
import { Routes, Route } from 'react-router-dom'
import Navbar from './components/layout/Navbar'
import Footer from './components/layout/Footer'
import Home from './pages/Home'
import About from './pages/About'
import Services from './pages/Services'
import Teams from './pages/Teams'
import BlogList from './pages/BlogList'
import CreateBlog from './pages/CreateBlog'
import Login from './pages/Login'

const App = () => {
  return (
    <div>
      <Navbar />
      <main>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/services" element={<Services />} />
          <Route path="/teams" element={<Teams />} />
          <Route path="/blog" element={<BlogList />} />
          <Route path="/blog/create" element={<CreateBlog />} />
          <Route path="/login" element={<Login />} />
        </Routes>
      </main>
      <Footer />
    </div>
  )
}
export default App
```

## Hasil Akhir Phase 1
- Dev server berjalan normal di `localhost:5173`
- Semua halaman bisa diakses via navbar
- URL berubah sesuai halaman yang dikunjungi
- Navbar dan Footer tampil di semua halaman