# Nirmala Residency & Homestay Website

A professional 4-page website for Nirmala Residency & Homestay in Badrinath, Uttarakhand.

## 🏨 About
Family-owned homestay serving pilgrims for over 20 years, located 200 meters from Badrinath Temple.

## 📁 Project Structure
```
homestay website/
├── index.html          # Homepage
├── rooms.html          # Room details & gallery
├── contact.html        # Contact & booking form
├── gallery.html        # Photo gallery
├── style.css           # All styling
└── README.md           # This file
```

## 🏠 Room Inventory
- **5 Two-bed rooms** - ₹1,800/night (couples)
- **5 Three-bed rooms** - ₹2,200/night (families)
- **Total capacity**: 25 guests

## 🎨 Design Features
- **Modern hotel booking design** (Booking.com style)
- **Mobile responsive** layout
- **Professional color scheme** (blue gradients, purple accents)
- **Smooth animations** with optimized performance
- **Glass-morphism effects**
- **Colored navigation boxes** (red, teal, blue, orange)

## 📱 Pages Overview

### 1. Homepage (index.html)
- **Hero section** with welcome message
- **Room showcase** with pricing
- **Amenities grid** (6 key features)
- **Location details** with distance to temple
- **Booking inquiry form** → redirects to contact page

### 2. Rooms Page (rooms.html)
- **Detailed room information**
- **Photo galleries** for each room type
- **Amenities comparison**
- **Booking policies**

### 3. Contact Page (contact.html)
- **Auto-filled booking form** (from homepage)
- **Dual contact numbers** (Owner + Manager)
- **WhatsApp integration**
- **Travel information**
- **Nearby attractions**

### 4. Gallery Page (gallery.html)
- **Photo collections** of rooms and property
- **Responsive image grid**

## 🔧 Technical Features

### Booking Flow
1. **Homepage form** → collects dates, room type, guests
2. **Automatic redirect** → transfers data to contact page
3. **Pre-filled contact form** → user completes personal details
4. **Email submission** → sends booking request

### Contact Integration
- **Owner contact**: +91 XXXXX XXXXX
- **Manager contact**: +91 XXXXX XXXXX
- **WhatsApp links** for both numbers
- **Email**: your-email@gmail.com

### Responsive Design
- **Desktop optimized** (1200px+)
- **Tablet friendly** (768px-1199px)
- **Mobile responsive** (320px-767px)

## 🎯 Key Sections

### Navigation
- **Colored gradient boxes** for each menu item
- **Smooth hover effects**
- **Mobile hamburger menu**

### Homepage Sections
- **Hero** (90vh) - Welcome & property info
- **Rooms & Amenities** (90vh) - Room cards + amenities grid
- **Location** (90vh) - Temple proximity & benefits
- **Booking** (90vh) - Inquiry form + CTA content

### Styling Highlights
- **Section heights**: Consistent 90vh for full-page viewing
- **Hover animations**: Cubic-bezier easing functions
- **Color gradients**: Professional blue (#74b9ff to #0984e3)
- **Button styles**: Pink-yellow gradient (#fd79a8 to #fdcb6e)

## 📧 Form Configuration

### Booking Form (Homepage)
```html
<form onsubmit="redirectToContact(event)">
```
- Validates required fields
- Transfers data via URL parameters
- Professional user flow

### Contact Form
```html
<form action="mailto:your-email@gmail.com" method="post" enctype="text/plain">
```
- Auto-fills from homepage data
- Collects complete booking information
- Email submission ready

## 🚀 Setup Instructions

1. **Replace placeholder content**:
   - Update `+91 XXXXX XXXXX` with real phone numbers
   - Change `your-email@gmail.com` to actual email
   - Update WhatsApp links with real numbers

2. **Add real images**:
   - Replace Unsplash URLs with actual property photos
   - Optimize images for web (WebP format recommended)

3. **Test booking flow**:
   - Homepage form → Contact page
   - Email form submission
   - Mobile responsiveness

## 📱 Mobile Optimization
- **Touch-friendly** buttons and forms
- **Readable fonts** on small screens
- **Optimized images** for faster loading
- **Compressed sections** for better mobile viewing

## 🎨 Color Palette
- **Primary Blue**: #74b9ff to #0984e3
- **Purple Accent**: #667eea, #764ba2
- **Button Gradient**: #fd79a8 to #fdcb6e
- **Text Colors**: #2c3e50 (headings), #666 (body)
- **Background**: White with #f8f9fa sections

## 📞 Contact Information Template
```
Owner: +91 XXXXX XXXXX (WhatsApp: https://wa.me/91XXXXXXXXX)
Manager: +91 XXXXX XXXXX (WhatsApp: https://wa.me/91XXXXXXXXX)
Email: your-email@gmail.com
```

## 🏔️ Location Details
- **Address**: Near Badrinath Temple, Badrinath, Uttarakhand 246422
- **Distance to temple**: 200 meters (2-minute walk)
- **Altitude**: 3,133 meters
- **Nearby attractions**: Tapt Kund, Brahma Kapal, Mana Village

---

**Built for**: Professional hotel booking experience
**Optimized for**: Pilgrims visiting Badrinath Temple
**Design style**: Modern, clean, trustworthy