# Coffee Haven - Coffee Shop Website

A beautiful, modern React coffee shop website with a responsive design, admin panel, and database integration.

## Features

- 🎨 Modern and elegant UI design
- 📱 Fully responsive (mobile, tablet, desktop)
- ☕ Coffee menu showcase
- 📖 About section
- 📞 Contact form
- 🔐 Admin authentication system
- 📊 Admin panel for managing menu items
- 🗄️ SQLite database backend
- 🎯 Smooth scrolling navigation
- ⚡ Fast and optimized

## Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn

### Installation

1. **Install frontend dependencies:**
```bash
npm install
```

2. **Install backend dependencies:**
```bash
cd server
npm install
cd ..
```

3. **Start the backend server:**
```bash
cd server
npm start
```

The backend will run on http://localhost:5000

4. **In a new terminal, start the frontend development server:**
```bash
npm start
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
```

This creates an optimized production build in the `build` folder.

## Project Structure

```
coffee-shop-website/
├── server/
│   ├── server.js          # Express backend server
│   ├── package.json       # Backend dependencies
│   ├── coffee_shop.db     # SQLite database (created automatically)
│   └── README.md          # Backend documentation
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navigation.js
│   │   ├── Hero.js
│   │   ├── Menu.js
│   │   ├── About.js
│   │   ├── Contact.js
│   │   ├── Footer.js
│   │   ├── Admin.js
│   │   └── Login.js
│   ├── context/
│   │   ├── MenuContext.js    # Menu state management
│   │   └── AuthContext.js    # Authentication state
│   ├── services/
│   │   └── api.js            # API service layer
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── package.json
└── README.md
```

## Technologies Used

### Frontend
- React 18
- CSS3 (with modern features)
- Google Fonts (Poppins & Playfair Display)

### Backend
- Node.js & Express
- MySQL/MariaDB (phpMyAdmin compatible)
- JWT for authentication
- bcryptjs for password hashing

### Database (4 Tables)
1. **admin_users** - Admin account management
2. **categories** - Menu item categories
3. **menu_items** - Coffee and pastry items
4. **orders** - Customer order tracking

## Admin Access

Default admin credentials:
- **Username:** `admin`
- **Password:** `admin123`

To access the admin panel:
1. Click "Admin" in the navigation
2. Login with the credentials above
3. Manage menu items (add, remove, update)

## API Endpoints

### Menu Items
- `GET /api/menu` - Get all menu items
- `GET /api/menu/:id` - Get menu item by ID
- `POST /api/menu` - Add new menu item (requires authentication)
- `PUT /api/menu/:id` - Update menu item (requires authentication)
- `DELETE /api/menu/:id` - Delete menu item (requires authentication)

### Authentication
- `POST /api/auth/login` - Login with username and password
- `GET /api/auth/verify` - Verify JWT token (requires authentication)

## Environment Variables

Create a `.env` file in the `server` directory (optional):
```
PORT=5000
JWT_SECRET=your-secret-key-here
```

## Customization

You can easily customize:
- Colors in component CSS files
- Menu items via the admin panel
- Contact information in `Contact.js` and `Footer.js`
- Content in all component files
- Database schema in `server/server.js`

## License

This project is open source and available for personal and commercial use.






