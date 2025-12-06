# 🔥 ShaderForge

**Interactive 3D Graphics Learning Platform**

Master Three.js and WebGL through hands-on lessons, exercises, and real-time code previews.

![ShaderForge](https://img.shields.io/badge/ShaderForge-Learn%203D%20Graphics-orange?style=for-the-badge)

## ✨ Features

- 🎓 **6 Learning Modules** - From fundamentals to advanced shaders
- 📝 **30+ Interactive Lessons** - Theory, code examples, and exercises
- 🖥️ **Monaco Code Editor** - Professional IDE experience
- 🎮 **Live 3D Preview** - See your code run in real-time
- 🔐 **GitHub OAuth** - Sign in to sync progress across devices
- 🏆 **Achievement System** - Unlock badges as you learn
- 📊 **Progress Tracking** - Track your learning journey

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/RafaelMurad/shaderforge.git
cd shaderforge

# Install dependencies and set up database
npm run setup

# Start development servers
npm run dev
```

This starts:
- **Web App**: http://localhost:3000
- **API**: http://localhost:3001

## 📁 Project Structure

```
shaderforge/
├── apps/
│   ├── web/          # Frontend (Vite + TypeScript + Three.js)
│   └── api/          # Backend (Express + Prisma + SQLite)
├── packages/         # Shared packages (future)
├── package.json      # Monorepo root
└── README.md
```

## 📚 Curriculum

| Module | Topics |
|--------|--------|
| 🎯 **Fundamentals** | Scene, Camera, Renderer, Animation Loop |
| 📦 **Geometries & Materials** | Built-in shapes, Material types, Groups |
| 🖼️ **Textures & Lighting** | Texture loading, UV mapping, Shadows |
| 🎥 **Cameras & Controls** | OrbitControls, Raycasting, Interaction |
| 🎬 **Animation & Physics** | GSAP, Keyframes, Physics basics |
| ✨ **Shaders & Post-Processing** | GLSL, Custom shaders, Effects |

## 🛠️ Development

```bash
# Start only the web app
npm run dev:web

# Start only the API
npm run dev:api

# Build for production
npm run build

# Clean all node_modules
npm run clean
```

## 🔧 Configuration

### Environment Variables

Create `.env` files in `apps/api/`:

```env
DATABASE_URL="file:./dev.db"
JWT_SECRET="your-secret-key"
PORT=3001
GITHUB_CLIENT_ID="your_github_client_id"
GITHUB_CLIENT_SECRET="your_github_client_secret"
GITHUB_CALLBACK_URL="http://localhost:3001/api/v1/auth/github/callback"
FRONTEND_URL="http://localhost:3000"
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

MIT License - See [LICENSE](LICENSE) for details.

---

**Built with ❤️ for the 3D graphics community**
