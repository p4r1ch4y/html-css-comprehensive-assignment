# Admin Dashboard

An interactive admin dashboard demonstrating advanced CSS layout techniques and modern web standards.

## 📋 Overview

This project showcases:
- Advanced CSS Grid for dashboard layout
- CSS custom properties for theming
- Responsive dashboard design
- Interactive data tables
- Modern form components

## 🗂️ File Structure

```
question2-dashboard/
├── dashboard.html      # Main dashboard page
├── css/
│   └── dashboard.css   # Dashboard stylesheet
└── images/
    └── user-avatar.txt # Avatar placeholder
```

## 🎯 Features

### Dashboard Layout
- **Sidebar**: Fixed navigation with user profile
- **Header**: Search bar, notifications, user menu
- **Main Content**: Stats cards, data tables, quick actions

### Key Components
- **Statistics Cards**: Revenue, users, orders, growth metrics
- **Data Tables**: Recent orders and user analytics
- **Quick Actions Form**: Add new product form
- **Navigation**: Sidebar with icons and active states

## 🎨 CSS Architecture

### CSS Custom Properties
```css
:root {
  --primary-color: #3b82f6;
  --secondary-color: #64748b;
  --success-color: #10b981;
  --warning-color: #f59e0b;
  --danger-color: #ef4444;
  --sidebar-width: 280px;
  --header-height: 70px;
}
```

### Advanced Layout
- **CSS Grid**: Dashboard structure with named areas
- **Flexbox**: Internal component layouts
- **Positioning**: Fixed sidebar, sticky headers, dropdowns

### Modern CSS Features
- CSS Grid with `grid-template-areas`
- Flexbox with `gap` property
- CSS custom properties
- `calc()` for responsive sizing
- `clamp()` for fluid typography

## 📱 Responsive Design

### Desktop (> 1024px)
- Full sidebar and header layout
- Two-column table layout
- Optimized spacing and typography

### Tablet (768px - 1024px)
- Adjusted sidebar width
- Single-column table layout
- Responsive component sizing

### Mobile (< 768px)
- Collapsible sidebar
- Stacked layouts
- Horizontal scrolling tables
- Touch-optimized interactions

## 🚀 Getting Started

1. Open `dashboard.html` in your web browser
2. Explore the sidebar navigation
3. Test responsive behavior by resizing
4. Interact with dropdown menus and forms

## 🛠️ Technologies Used

- **HTML5**: Semantic structure, forms, tables
- **CSS3**: Advanced Grid, Flexbox, custom properties
- **No JavaScript**: Pure CSS interactions

## 🎯 Learning Objectives Demonstrated

- Advanced CSS Grid layouts
- CSS custom properties for theming
- Responsive dashboard design
- Table styling and interactions
- Form component design
- Modern CSS techniques

## 📊 Dashboard Sections

### Statistics Cards
- Revenue, Users, Orders, Growth metrics
- Hover effects and visual feedback
- Color-coded status indicators

### Data Tables
- Recent orders with status badges
- User analytics with rowspan/colspan
- Zebra striping and hover effects
- Sticky table headers

### Quick Actions
- Multi-fieldset product form
- Various input types (text, select, number, file)
- Radio buttons and checkboxes
- Form validation styling

## 🔧 Browser Compatibility

Tested and compatible with:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 📝 Technical Highlights

- **CSS Grid Areas**: Named grid areas for layout
- **Custom Properties**: Dynamic theming system
- **Responsive Tables**: Mobile-optimized table display
- **Interactive Elements**: CSS-only dropdowns and hover states
- **Modern Selectors**: Advanced CSS selector usage

## 🎨 Design System

- **Colors**: Professional blue-based palette
- **Typography**: Clean, readable font stack
- **Spacing**: Consistent spacing scale
- **Shadows**: Subtle shadow system for depth
- **Borders**: Consistent border radius and styling

---

*This dashboard demonstrates enterprise-level CSS techniques for modern web applications.*