# 📚 BookNest - Modern E-commerce Book Store

A modern, full-stack e-commerce platform for selling books online. Built with PHP, MySQL, and modern JavaScript with a clean, responsive design and comprehensive features. **Production-ready with optimized performance and clean codebase.**


## ✨ Key Features

### 🛒 E-commerce Features
- **Product Catalog**: Browse books by categories (Anime/Manga, Top Books, Islamic Books)
- **Shopping Cart**: Add/remove items, quantity management, real-time updates
- **User Authentication**: Secure login/registration system with session management
- **Order Management**: Complete order processing and history tracking
- **Search & Filter**: Advanced search and category filtering with visual feedback
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Profile Management**: User profiles with file upload and management

### 🎨 UI/UX Features
- **Modern Design**: Clean, professional interface with gradient branding
- **Auto-rotating Carousel**: Featured books showcase on homepage (3-second intervals)
- **Interactive Elements**: Hover effects, smooth transitions, loading states
- **Consistent Navigation**: Unified header across all pages with search integration
- **Toast Notifications**: Real-time feedback for user actions
- **Cart Badge**: Live cart item counter with modal functionality
- **Form Styling**: Consistent white backgrounds with proper borders and focus states

### 📱 Responsive Features
- **Mobile-First**: Optimized for all device sizes
- **Touch-Friendly**: Large buttons and touch targets
- **Progressive Enhancement**: Works on all modern browsers
- **Performance Optimized**: Fast loading with optimized assets

## 🏗️ Project Structure

```
booknest/
├── app/                    # Backend application
│   ├── config/            # Configuration files
│   │   └── database.php   # Database connection
│   ├── controllers/       # API controllers
│   │   ├── books.php      # Book management API
│   │   ├── cart.php       # Cart management API
│   │   ├── orders.php     # Order management API
│   │   ├── login.php      # Authentication API
│   │   ├── register.php   # Registration API
│   │   ├── logout.php     # Logout API
│   │   ├── check-auth.php # Auth verification API
│   │   ├── update-profile.php # Profile management API
│   │   ├── upload-file.php # File upload API
│   │   └── manage-files.php # File management API
│   ├── uploads/           # User uploads
│   │   ├── profiles/      # Profile pictures
│   │   ├── documents/     # User documents
│   │   └── temp/          # Temporary files
│   └── utils/             # Utility functions
│       ├── file_handler.php # File handling utilities
│       └── setup-ecommerce.php # Database setup script
├── public/                # Frontend files
│   ├── assets/            # Static assets
│   │   └── images/        # Image assets
│   │       ├── books/     # Book cover images
│   │       └── anime/     # Anime/manga images
│   ├── pages/             # HTML pages
│   │   ├── shop.html      # Book browsing page
│   │   ├── details.html   # Book details page
│   │   ├── login.html     # User login
│   │   ├── register.html  # User registration
│   │   ├── orders.html    # Order history
│   │   ├── profile.html   # User profile
│   │   ├── about.html     # About page
│   │   └── contact.html   # Contact page
│   ├── scripts/           # JavaScript files
│   │   ├── auth.js        # Authentication management
│   │   ├── ecommerce.js   # E-commerce functionality
│   │   └── script.js      # Main script
│   └── index.html         # Homepage
├── database/              # Database schemas
│   ├── init_database.sql  # Initial database setup
│   └── ecommerce_schema.sql # E-commerce database schema
└── README.md              # Project documentation
```

## 🚀 Quick Start

### Prerequisites
- **XAMPP** (Apache + MySQL + PHP)
- **PHP 7.4+**
- **MySQL 5.7+**

### Installation

1. **Clone/Download the project**
   ```bash
   # Place in XAMPP htdocs directory
   C:\xampp\htdocs\booknest\
   ```

2. **Start XAMPP Services**
   ```bash
   # Start Apache and MySQL services in XAMPP Control Panel
   ```

3. **Database Setup**
   ```bash
   cd booknest/app/utils
   php setup-ecommerce.php
   ```

4. **Access the application**
   - Open your browser
   - Navigate to: `http://localhost/booknest/public/`

## 🛠️ Technology Stack

### Frontend
- **HTML5**: Semantic markup and modern structure
- **CSS3**: Tailwind CSS framework with custom components
- **JavaScript (ES6+)**: Modern JavaScript with async/await, classes, and modules
- **Font Awesome 6.0**: Comprehensive icon library
- **Responsive Design**: Mobile-first approach

### Backend
- **PHP 7.4+**: Server-side logic and API endpoints
- **MySQL**: Relational database management
- **RESTful APIs**: Clean, stateless API design
- **Session Management**: Secure user authentication
- **File Upload**: Secure file handling and storage

## 📱 Features Overview

### 🏠 Homepage
- **Hero Section**: Eye-catching introduction with call-to-action buttons
- **Auto-rotating Carousel**: Featured books showcase (3-second intervals)
- **Category Sections**: Top Books, Islamic Books, Anime & Manga
- **Responsive Navigation**: Sticky header with search and cart integration
- **Clean Design**: Removed redundant elements and optimized layout

### 🛍️ Shop Page
- **Category Filtering**: Filter by Anime, Top Books, Islamic categories with visual feedback
- **Search Functionality**: Real-time book search with proper styling
- **Sort Options**: Sort by price, popularity, etc.
- **Product Cards**: Interactive cards with hover effects and quantity management
- **Quick Add to Cart**: One-click cart addition with quantity selection and price updates

### 👤 User Features
- **Authentication**: Secure login/registration system with redirect functionality
- **Profile Management**: User profile with avatar upload and file management
- **Order History**: Complete order tracking and management
- **Cart Management**: Persistent cart across sessions with real-time updates

### 🎨 Design Features
- **Modern UI**: Clean, professional design with blue gradient branding
- **Consistent Navigation**: Unified header across all pages
- **Interactive Elements**: Smooth transitions and hover effects
- **Toast Notifications**: Real-time user feedback
- **Loading States**: Professional loading indicators

## 🔧 Recent Updates & Optimizations

### 🧹 Code Cleanup & Optimization
- ✅ **Removed Unused Files**: Eliminated blog images, profile images, and forgot password page
- ✅ **Console Log Cleanup**: Removed all debug console.log statements for production
- ✅ **Error Handling**: Improved error handling with silent fallbacks
- ✅ **Performance Optimization**: Optimized JavaScript functions and removed redundant code
- ✅ **Asset Optimization**: Removed unused images (saved ~500KB)

### 🎨 UI/UX Improvements
- ✅ **Unified Header Design**: Consistent navigation across all pages
- ✅ **Auto-rotating Carousel**: Featured books showcase on homepage
- ✅ **Modern Button Design**: Pill-shaped "Add to Cart" buttons with icons
- ✅ **Responsive Search**: Full-width search bar with proper styling
- ✅ **Cart Integration**: Live cart badge and modal functionality
- ✅ **Image Optimization**: Fixed book cover image loading issues
- ✅ **Form Consistency**: Unified styling across all forms with white backgrounds

### ⚡ Functionality Enhancements
- ✅ **Category Filtering**: Dynamic filter buttons with visual feedback
- ✅ **Quantity Management**: Real-time price updates with quantity changes
- ✅ **Search Styling**: White background with proper borders and focus states
- ✅ **Navigation Cleanup**: Removed redundant links and improved structure
- ✅ **Profile Picture Display**: Fixed profile picture loading and display
- ✅ **File Management**: Complete file upload and management system

### 🔧 Technical Improvements
- ✅ **API URL Fixes**: Corrected base URLs for all API endpoints
- ✅ **Database Setup**: Automated database initialization script
- ✅ **Error Handling**: Improved error messages and user feedback
- ✅ **Code Organization**: Better structured JavaScript modules
- ✅ **Security**: Enhanced input validation and SQL injection protection

## 🎯 Key Features in Detail

### 📚 Book Management
- **Comprehensive Catalog**: 13+ sample books across multiple categories
- **Rich Product Details**: Title, author, description, price, stock quantity
- **Image Management**: High-quality book cover images with proper loading
- **Category Organization**: Anime/Manga, Top Books, Islamic Books

### 🛒 Shopping Experience
- **Intuitive Cart**: Add items with quantity selection and real-time price updates
- **Real-time Updates**: Live price calculations and stock checking
- **Persistent Cart**: Cart items saved across browser sessions
- **Checkout Process**: Complete order placement workflow with form validation

### 🔍 Search & Discovery
- **Advanced Search**: Search by title, author, or description
- **Category Filtering**: Filter books by genre/category with visual feedback
- **Sort Options**: Sort by price, popularity, or date
- **Related Books**: Discover similar titles

### 👤 User Management
- **Secure Authentication**: Email/password registration and login
- **Profile System**: User profiles with customizable information and file upload
- **Order Tracking**: Complete order history and status
- **Session Management**: Secure user sessions with token-based authentication
- **File Management**: Upload, view, and delete user files

## 🚀 Performance Features

- **Optimized Images**: Compressed book cover images for fast loading
- **Lazy Loading**: Efficient image loading strategies
- **Minified Assets**: Optimized CSS and JavaScript
- **Caching**: Browser caching for static assets
- **Responsive Images**: Adaptive image sizing for different devices
- **Code Optimization**: Removed debug code and console statements
- **Asset Cleanup**: Eliminated unused files and images

## 🔒 Security Features

- **SQL Injection Prevention**: Prepared statements for all database queries
- **XSS Protection**: Input sanitization and output encoding
- **CSRF Protection**: Token-based request validation
- **Secure File Uploads**: Validated file types and sizes
- **Password Hashing**: Secure password storage with hashing
- **Session Security**: Secure token-based session management
- **Input Validation**: Comprehensive form validation and sanitization

## 📱 Browser Support

- **Chrome**: 90+
- **Firefox**: 88+
- **Safari**: 14+
- **Edge**: 90+
- **Mobile Browsers**: iOS Safari, Chrome Mobile

## 🧪 Testing & Quality Assurance

- ✅ **API Testing**: All endpoints verified and working correctly
- ✅ **Authentication Testing**: Login, register, and session management tested
- ✅ **Cart Functionality**: Add, update, remove, and checkout tested
- ✅ **File Upload**: Profile pictures and document upload tested
- ✅ **Responsive Design**: Tested across multiple device sizes
- ✅ **Error Handling**: Comprehensive error scenarios tested

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Tailwind CSS** for the utility-first CSS framework
- **Font Awesome** for comprehensive icon library
- **XAMPP** for the local development environment
- **Modern JavaScript** for enhanced user experience


