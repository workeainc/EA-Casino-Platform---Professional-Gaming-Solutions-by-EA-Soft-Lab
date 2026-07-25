# 🎰 EA Casino Platform

<div align="center">

![EA Soft Lab](https://img.shields.io/badge/EA%20Soft%20Lab-Professional%20Software%20Development-blue?style=for-the-badge&logo=code&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-5.7-red?style=for-the-badge&logo=laravel&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-2.x-green?style=for-the-badge&logo=vue.js&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-7.1+-purple?style=for-the-badge&logo=php&logoColor=white)

**Professional Casino Gaming Platform by EA Soft Lab**  
*A sister concern of EA Inc.*

[![Website](https://img.shields.io/badge/Website-easoftlab.com-blue?style=for-the-badge&logo=globe&logoColor=white)](https://www.easoftlab.com/)
[![GitHub](https://img.shields.io/badge/GitHub-workeainc-grey?style=for-the-badge&logo=github&logoColor=white)](https://github.com/workeainc)
[![Email](https://img.shields.io/badge/Email-contact@easoftlab.com-red?style=for-the-badge&logo=mail&logoColor=white)](mailto:contact@easoftlab.com)

</div>

---

## 📋 Table of Contents

- [🎯 Overview](#-overview)
- [✨ Features](#-features)
- [🎮 Games](#-games)
- [🛠️ Technology Stack](#️-technology-stack)
- [📦 Installation](#-installation)
- [⚙️ Configuration](#️-configuration)
- [🚀 Usage](#-usage)
- [🏗️ Architecture](#️-architecture)
- [📁 Project Structure](#-project-structure)
- [🔧 API Endpoints](#-api-endpoints)
- [🎨 Frontend Components](#-frontend-components)
- [💾 Database Schema](#-database-schema)
- [🔒 Security Features](#-security-features)
- [📱 Responsive Design](#-responsive-design)
- [🧪 Testing](#-testing)
- [📈 Performance](#-performance)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [📞 Support](#-support)

---

## 🎯 Overview

**EA Casino Platform** is a professional-grade web-based casino application developed by **EA Soft Lab**, featuring modern gaming mechanics, secure user authentication, and real-time balance management. Built with Laravel 5.7 and Vue.js, it provides an engaging and secure gaming experience.

### 🎪 Key Highlights

- **Professional Gaming Experience**: Industry-standard casino games
- **Real-time Balance Management**: Instant cash updates and transactions
- **Secure Authentication**: Laravel-based user management system
- **Modern UI/UX**: Responsive design with smooth animations
- **Scalable Architecture**: MVC pattern with component-based frontend

---

## ✨ Features

### 🔐 **Authentication & Security**
- User registration and login system
- Password reset functionality
- CSRF protection
- Secure session management
- Middleware-based route protection

### 💰 **Balance Management**
- Real-time cash balance tracking
- Secure balance top-up system
- Transaction history
- AJAX-powered updates

### 🎮 **Gaming Features**
- **Blackjack**: Complete card game with hit/stand/double options
- **Slots**: 3x3 slot machine with multiple paylines
- Real-time game state management
- Animated card dealing and slot spinning
- Win/lose/draw detection with notifications

### 🎨 **User Experience**
- Responsive Bootstrap design
- SweetAlert2 notifications
- Smooth CSS animations
- Professional casino aesthetics
- Mobile-friendly interface

---

## 🎮 Games

### 🃏 **Blackjack**
- **Rules**: Standard blackjack gameplay
- **Features**: 
  - Hit, Stand, Double options
  - Dealer draws to 16+
  - Blackjack pays 2.5x
  - Card animations
  - Real-time score calculation

### 🎰 **Slots**
- **Grid**: 3x3 slot machine
- **Paylines**: 5 lines (horizontal, diagonal)
- **Symbols**: Cherry, Orange, Plum, Bell, Bar, Seven
- **Payouts**:
  - Cherry: 2x (2), 14x (3)
  - Orange: 3x (2), 24x (3)
  - Plum: 32x (3)
  - Bell: 40x (3)
  - Bar: 50x (3)
  - Seven: 100x (3)

---

## 🛠️ Technology Stack

### **Backend**
- **Framework**: Laravel 5.7
- **Language**: PHP 7.1+
- **Database**: MySQL
- **Authentication**: Laravel Auth
- **API**: RESTful endpoints

### **Frontend**
- **Framework**: Vue.js 2.x
- **Styling**: Bootstrap 4
- **Animations**: CSS3 Transitions
- **Notifications**: SweetAlert2
- **HTTP Client**: Axios

### **Development Tools**
- **Package Manager**: Composer
- **Build Tool**: Laravel Mix
- **Version Control**: Git
- **Testing**: PHPUnit

---

## 📦 Installation

### **Prerequisites**
- PHP 7.1 or higher
- Composer
- MySQL
- Node.js & NPM
- Web server (Apache/Nginx)

### **Step-by-Step Installation**

1. **Clone the repository**
   ```bash
   git clone https://github.com/workeainc/ea-casino-platform.git
   cd ea-casino-platform
   ```

2. **Install PHP dependencies**
   ```bash
   composer install
   ```

3. **Install Node.js dependencies**
   ```bash
   npm install
   ```

4. **Environment setup**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Database configuration**
   ```bash
   # Update .env file with your database credentials
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=ea_casino
   DB_USERNAME=your_username
   DB_PASSWORD=your_password
   ```

6. **Run migrations**
   ```bash
   php artisan migrate
   ```

7. **Compile assets**
   ```bash
   npm run dev
   # or for production
   npm run production
   ```

8. **Start the server**
   ```bash
   php artisan serve
   ```

---

## ⚙️ Configuration

### **Environment Variables**
```env
APP_NAME="EA Casino Platform"
APP_ENV=production
APP_KEY=base64:your_generated_key
APP_DEBUG=false
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ea_casino
DB_USERNAME=root
DB_PASSWORD=

MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS=null
MAIL_FROM_NAME="${APP_NAME}"
```

### **Game Configuration**
- **Blackjack**: Card values and payouts in `app/Blackjack.php`
- **Slots**: Symbol payouts in `resources/js/components/SlotsComponent.vue`

---

## 🚀 Usage

### **User Registration & Login**
1. Visit the application URL
2. Click "Register" to create an account
3. Log in with your credentials
4. Access the dashboard to view available games

### **Playing Games**
1. **Blackjack**: 
   - Set your bet amount
   - Click "GO" to start
   - Use Hit/Stand/Double options
   - Win/lose based on standard blackjack rules

2. **Slots**:
   - Choose bet amount (10, 50, or 100)
   - Click spin button
   - Win based on matching symbols

### **Balance Management**
- View current balance in the navigation bar
- Click "Top up balance" to add funds
- Balance updates automatically after each game

---

## 🏗️ Architecture

### **MVC Pattern**
```
app/
├── Http/Controllers/     # Request handling
├── Models/               # Data models
├── Blackjack.php         # Blackjack game logic
├── Slots.php            # Slots game logic
└── User.php             # User model

resources/
├── views/               # Blade templates
├── js/components/       # Vue.js components
└── sass/               # Stylesheets

routes/
└── web.php             # Route definitions
```

### **Component Architecture**
- **Backend**: Laravel controllers handle business logic
- **Frontend**: Vue.js components manage game state
- **Communication**: AJAX requests for real-time updates

---

## 📁 Project Structure

```
ea-casino-platform/
├── app/
│   ├── Http/Controllers/
│   │   ├── Auth/           # Authentication controllers
│   │   ├── BalanceController.php
│   │   ├── BlackjackController.php
│   │   ├── HomeController.php
│   │   └── SlotsController.php
│   ├── Blackjack.php       # Blackjack game model
│   ├── Slots.php          # Slots game model
│   └── User.php           # User model
├── database/
│   ├── migrations/        # Database migrations
│   └── seeds/            # Database seeders
├── public/
│   ├── css/              # Compiled CSS
│   ├── js/               # Compiled JavaScript
│   └── img/              # Game assets
│       ├── cards/        # Playing card images
│       └── slots/        # Slot machine symbols
├── resources/
│   ├── js/
│   │   └── components/    # Vue.js components
│   └── views/            # Blade templates
├── routes/
│   └── web.php          # Web routes
├── composer.json        # PHP dependencies
├── package.json         # Node.js dependencies
└── README.md           # This file
```

---

## 🔧 API Endpoints

### **Authentication**
- `POST /login` - User login
- `POST /register` - User registration
- `POST /logout` - User logout
- `POST /password/reset` - Password reset

### **Game Management**
- `GET /home` - Dashboard
- `GET /blackjack` - Blackjack game
- `GET /slots` - Slots game
- `PUT /updatecash` - Update user balance

### **Balance Management**
- `GET /balance/{id}/edit` - Balance edit form
- `PUT /balance/{id}` - Update balance

---

## 🎨 Frontend Components

### **BlackjackComponent.vue**
- Game state management
- Card dealing logic
- Win/lose detection
- Balance updates
- Animations

### **SlotsComponent.vue**
- Slot machine logic
- Payline calculations
- Spinning animations
- Payout calculations

### **Layout Components**
- Navigation bar with user info
- Responsive design
- Game selection interface

---

## 💾 Database Schema

### **Users Table**
```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    email_verified_at TIMESTAMP NULL,
    password VARCHAR(255) NOT NULL,
    cash DOUBLE NOT NULL DEFAULT 0,
    remember_token VARCHAR(100) NULL,
    created_at TIMESTAMP NULL,
    updated_at TIMESTAMP NULL
);
```

### **Password Resets Table**
```sql
CREATE TABLE password_resets (
    email VARCHAR(255) NOT NULL,
    token VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NULL,
    INDEX(email)
);
```

---

## 🔒 Security Features

- **CSRF Protection**: All forms protected with CSRF tokens
- **Authentication Middleware**: Protected routes require login
- **Password Hashing**: Laravel's built-in password hashing
- **SQL Injection Prevention**: Eloquent ORM protection
- **XSS Protection**: Blade template escaping
- **Session Security**: Secure session configuration

---

## 📱 Responsive Design

- **Mobile-First**: Bootstrap responsive grid system
- **Cross-Browser**: Compatible with modern browsers
- **Touch-Friendly**: Optimized for mobile devices
- **Adaptive Layout**: Adjusts to different screen sizes

---

## 🧪 Testing

### **Running Tests**
```bash
# Run PHPUnit tests
php artisan test

# Run specific test suite
php artisan test --testsuite=Feature
php artisan test --testsuite=Unit
```

### **Test Coverage**
- Authentication tests
- Game logic tests
- Balance management tests
- API endpoint tests

---

## 📈 Performance

### **Optimization Features**
- **Asset Compilation**: Laravel Mix for optimized assets
- **Database Indexing**: Optimized database queries
- **Caching**: Laravel caching mechanisms
- **CDN Ready**: Static asset optimization

### **Performance Metrics**
- **Page Load Time**: < 2 seconds
- **Game Response Time**: < 500ms
- **Database Queries**: Optimized with Eloquent
- **Asset Size**: Minified CSS/JS

---

## 🤝 Contributing

We welcome contributions from the community! Please follow these guidelines:

### **Development Process**
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### **Code Standards**
- Follow PSR-12 coding standards
- Write comprehensive tests
- Update documentation
- Ensure backward compatibility

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Support

<div align="center">

### **EA Soft Lab - Professional Software Development & Consulting**

| **Channel** | **Link** | **Response Time** |
|-------------|----------|-------------------|
| **🌐 Website** | [www.easoftlab.com](https://www.easoftlab.com/) | 24 hours |
| **📧 Email** | [contact@easoftlab.com](mailto:contact@easoftlab.com) | 24 hours |
| **💬 Telegram** | [@emranulhsn](https://t.me/emranulhsn) | 2-4 hours |
| **📱 WhatsApp** | [+8801973772272](https://wa.me/8801973772272) | 2-4 hours |
| **🐛 Issues** | [GitHub Issues](https://github.com/workeainc/ea-casino-platform/issues) | 48 hours |

</div>

---

<div align="center">

**Made with ❤️ by [EA Soft Lab](https://www.easoftlab.com/)**

*A sister concern of EA Inc.*

[![Website](https://img.shields.io/badge/Website-easoftlab.com-blue?style=for-the-badge&logo=globe&logoColor=white)](https://www.easoftlab.com/)
[![GitHub](https://img.shields.io/badge/GitHub-workeainc-grey?style=for-the-badge&logo=github&logoColor=white)](https://github.com/workeainc)
[![Email](https://img.shields.io/badge/Email-contact@easoftlab.com-red?style=for-the-badge&logo=mail&logoColor=white)](mailto:contact@easoftlab.com)

</div>
