# Terry Laboratories CRM

A modern customer relationship management system for tracking sample shipments, follow-ups, and sales conversions.

## Overview

This CRM tracks 200+ sample shipments with comprehensive analytics and follow-up management. Built with React, it provides real-time insights into conversion rates, product performance, and regional sales data.

## Key Features

- **Sample Tracking** - Complete records of all sample shipments with contact details
- **Follow-up Management** - Schedule and track customer follow-ups with automated reminders
- **Email Templates** - Context-aware email generation based on customer status
- **Analytics Dashboard** - Real-time metrics and conversion tracking
- **Product Analysis** - SKU-level conversion rates and performance insights
- **Regional Tracking** - Territory-based performance metrics
- **Data Export** - CSV export for reporting and analysis
- **Persistent Storage** - Automatic saving of all notes and changes

## Analytics & Metrics

### Current Performance
- **Total Samples Tracked:** 200+
- **Overall Conversion Rate:** 29.2%
- **Account Conversion Rate:** 40.5%
- **Date Range:** June 2025 - February 2026

### Key Insights
- Product-level conversion tracking
- Top performing SKUs identified
- Regional performance comparison (East vs West)
- Customer follow-up status monitoring
- Purchase order tracking

## Tech Stack

- **Frontend:** React 18.2
- **Styling:** Tailwind CSS 3.3
- **Build Tool:** Vite 4.3
- **Icons:** Lucide React
- **Storage:** Browser localStorage

## Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## Deployment

### Vercel (Recommended)
```bash
npm install -g vercel
vercel
```

### Netlify
```bash
npm install -g netlify-cli
npm run build
netlify deploy --prod
```

## Usage

### Dashboard View
- View all samples with filtering and sorting
- See conversion rates and performance metrics
- Track follow-up status

### Follow-up Management
- Identify samples needing follow-up
- Set follow-up due dates
- Track overdue items

### Email Templates
- Automatically generate follow-up emails based on:
  - Initial sample follow-up
  - Second/third follow-ups
  - Purchase order requests
  - Custom scenarios

### Data Management
- Add new sample entries
- Edit existing records
- Merge duplicate entries
- Export data to CSV

## Features in Detail

### Sample Tracking
- Company and contact information
- Product/SKU details
- Sample ship dates
- New customer/product flags
- Purchase status tracking
- Lost bid tracking
- Technical reasons for rejection

### Analytics
- Sample-to-purchase conversion rates
- Account-level conversion rates
- Product performance by SKU
- Regional distribution
- Monthly averages
- Top performing products

### Follow-up System
- Automated email template generation
- Follow-up due date scheduling
- Overdue tracking
- Notes and communication history
- Status-based filtering

## Project Structure

```
terry-labs-crm/
├── src/
│   ├── App.jsx          # Main CRM component
│   ├── main.jsx         # Application entry point
│   └── index.css        # Tailwind CSS styles
├── index.html           # HTML template
├── package.json         # Dependencies and scripts
├── vite.config.js       # Vite configuration
└── tailwind.config.js   # Tailwind configuration
```

## Data Management

### Storage
All data is stored locally in the browser using localStorage. This provides:
- No external database required
- Instant load times
- Privacy (data never leaves the browser)
- Easy backup via CSV export

### Data Model
Each sample entry includes:
- Company name and contact
- Email address
- Regional territory
- Product(s) sampled
- Sample date
- Status flags (new customer, new product, purchased, etc.)
- Follow-up notes and dates
- Next follow-up due date

## Business Value

### Time Savings
- Eliminates manual tracking in spreadsheets
- Auto-generates follow-up emails
- Estimated 5+ hours saved per week

### Insights
- Identifies high-converting products
- Highlights underperforming territories
- Tracks sales pipeline health
- Measures conversion rates

### Workflow Improvement
- No leads fall through the cracks
- Systematic follow-up process
- Clear visibility into pipeline
- Data-driven decision making

## Future Enhancements

Potential additions:
- Multi-user support with authentication
- Email API integration (Gmail, Outlook)
- CRM system integration
- Mobile app version
- Advanced reporting and forecasting
- Automated email sending
- Calendar integration

## Requirements

- Node.js 18+
- Modern web browser (Chrome, Firefox, Safari, Edge)

## Browser Compatibility

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

Proprietary - Terry Laboratories

---

**Version:** 1.0.0  
**Last Updated:** March 2026  
**Built with:** React + Vite + Tailwind CSS
