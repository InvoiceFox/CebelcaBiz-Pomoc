# Proposed Screenshots List - Čebelca BIZ Help Pages

> **Purpose:** This list defines the critical screenshots needed to enhance the Hugo help pages. Keep this list manageable and focused on high-impact visuals.

## Priority 1: Critical Interface Screenshots (15 screenshots)

### Web Računi Interface
1. **dashboard-overview.png** - Main dashboard with recent invoices and key metrics
2. **invoice-creation-form.png** - New invoice creation form (empty state)
3. **invoice-creation-filled.png** - Invoice form with sample data filled
4. **partner-management.png** - Partner (customer) list and management interface
5. **product-catalog.png** - Product/service catalog with sample items

### Mobile MOBI Interface  
6. **mobi-main-screen.png** - MOBI app main screen with menu options
7. **mobi-invoice-creation.png** - Mobile invoice creation interface
8. **mobi-settings.png** - Mobile settings screen
9. **mobi-printer-setup.png** - Bluetooth printer pairing screen

### Skladišče (Inventory)
10. **inventory-dashboard.png** - Inventory main dashboard
11. **product-details.png** - Product detail view with stock levels
12. **inventory-transfer.png** - Stock transfer between warehouses

### E-računi (E-invoices)
13. **e-invoice-generation.png** - E-invoice generation dialog
14. **e-invoice-xml-preview.png** - XML structure preview
15. **peppol-settings.png** - PEPPOL configuration screen

## Priority 2: Workflow Screenshots (12 screenshots)

### Document Workflows
16. **advance-payment-step1.png** - Advance payment invoice creation
17. **advance-payment-step2.png** - Final invoice with advance deduction  
18. **foreign-invoice-settings.png** - Settings for international invoicing
19. **tax-register-setup.png** - Tax cash register configuration

### Settings and Configuration
20. **company-settings.png** - Basic company information form
21. **tax-settings.png** - Tax (DDV) configuration screen
22. **email-templates.png** - Email template customization
23. **numbering-setup.png** - Invoice numbering configuration

### Reports and Analytics
24. **sales-report.png** - Monthly sales report view
25. **ddv-report.png** - VAT report for tax authorities
26. **partner-analytics.png** - Customer analytics dashboard
27. **inventory-reports.png** - Stock reports and analytics

## Priority 3: Process Documentation (8 screenshots)

### Step-by-Step Processes
28. **camscanner-upload.png** - CamScanner app uploading to Google Drive
29. **google-drive-automation.png** - Google Apps Script execution log
30. **api-webhook-setup.png** - Webhook configuration interface
31. **backup-restore.png** - Data backup and restore interface

### Integration Examples
32. **woocommerce-sync.png** - WooCommerce integration settings
33. **opencart-mapping.png** - OpenCart field mapping configuration
34. **api-testing.png** - API testing interface with sample requests
35. **digital-certificate.png** - Digital certificate import process

## Screenshot Specifications

### Technical Requirements
- **Resolution:** 1920x1080 for desktop, 390x844 for mobile
- **Format:** PNG with transparency where needed
- **File size:** Max 500KB each (optimize with TinyPNG)
- **Quality:** High enough to read all text clearly

### Naming Convention
```
{module}_{function}_{step}.png

Examples:
racuni_izdaja_korak1.png
mobi_nastavitve_glavni.png  
skladisce_inventura_pregled.png
eracuni_xml_struktura.png
```

### Content Guidelines
- Use **realistic sample data** (not "Test Test Test")
- **Blur sensitive information** (real tax numbers, emails)
- Include **meaningful context** (realistic company names, addresses)
- Show **successful states** (green checkmarks, completed forms)
- **Highlight important elements** with colored borders/arrows when needed

## Sample Data Templates

### Company Information
```
Naziv: Vzorčno podjetje d.o.o.
Naslov: Poslovna ulica 15
Kraj: Ljubljana
Poštna številka: 1000  
Davčna št: SI12345678
Reg. št: 1234567000
Tel: 01 234 56 78
Email: info@vzorcno-podjetje.si
```

### Partner Examples
```
Partner 1: ABC Trgovina d.o.o., Ljubljana
Partner 2: XYZ Storitve s.p., Maribor  
Partner 3: Javna ustanova DEMO, Celje
```

### Product Examples
```
Storitev 1: Računalniške storitve (50€/h)
Izdelek 1: USB ključ 32GB (15€/kos)
Material 1: Pisarniški papir A4 (8€/paket)
```

## Image Organization Structure

### Directory Layout
```
static/images/help/
├── racuni/
│   ├── osnove/
│   ├── eracuni/
│   └── nastavitve/
├── mobi/
│   ├── setup/
│   ├── uporaba/
│   └── nastavitve/
├── skladisce/
│   ├── osnove/
│   └── porocila/
├── workflows/
│   └── avtomatizacija/
└── integracije/
    ├── api/
    └── etrgovine/
```

## Implementation Strategy

### Phase 1: Core Interface (Weeks 1-2)
Take screenshots 1-15 (Priority 1 - Critical Interface)

### Phase 2: Workflows (Weeks 3-4)  
Take screenshots 16-27 (Priority 2 - Workflow Screenshots)

### Phase 3: Advanced Features (Week 5)
Take screenshots 28-35 (Priority 3 - Process Documentation)

## Quality Assurance Checklist

Before finalizing each screenshot:

- [ ] **Text is readable** at normal viewing size
- [ ] **No sensitive data** is visible  
- [ ] **Consistent styling** across similar screenshots
- [ ] **Proper file naming** according to convention
- [ ] **Optimized file size** (compressed but clear)
- [ ] **Alt text prepared** for accessibility

## Maintenance Plan

### Regular Updates
- **Quarterly review** of screenshots for interface changes
- **Update screenshots** when major UI changes occur
- **Version control** old screenshots in archive folder

### Responsibility
- **Product team:** Identifies when screenshots need updating
- **Documentation team:** Takes and processes new screenshots
- **QA team:** Reviews for quality and consistency

---

**Note:** This list prioritizes the most impactful screenshots that will significantly improve user understanding. Start with Priority 1 and expand based on time and resources available.