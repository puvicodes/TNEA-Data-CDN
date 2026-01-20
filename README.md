# TNEA College Data CDN

> **Public CDN for TNEA (Tamil Nadu Engineering Admissions) College Cutoff Data**

This repository hosts the college cutoff data for the TNEA Cutoff Calculator tool. The data is publicly accessible via CDN for use in web applications.

---

## 📊 What's Inside

- **`tnea_colleges.js`** - Complete dataset of 3000+ Tamil Nadu engineering colleges
- Contains 2024 cutoff data for all communities (OC, BC, MBC, SC, ST)
- Includes college names, departments, and counseling codes

---

## 🚀 Usage

### Via jsDelivr CDN (Recommended - Fast & Cached)

```html
<script src="https://cdn.jsdelivr.net/gh/puvicodes/TNEA-Data-CDN@main/tnea_colleges.js"></script>
```

### Via GitHub Raw (Direct)

```html
<script src="https://raw.githubusercontent.com/puvicodes/TNEA-Data-CDN/main/tnea_colleges.js"></script>
```

### Example Implementation

```html
<!DOCTYPE html>
<html>
<head>
    <title>TNEA Calculator</title>
</head>
<body>
    <!-- Load the data -->
    <script src="https://cdn.jsdelivr.net/gh/puvicodes/TNEA-Data-CDN@main/tnea_colleges.js"></script>
    
    <!-- Use the data -->
    <script>
        // Data is available as 'tnea_raw_data' variable
        console.log(tnea_raw_data); // Shows all college data
        
        // Parse and use
        const lines = tnea_raw_data.trim().split('\n');
        // Process your data...
    </script>
</body>
</html>
```

---

## 📋 Data Format

The data is tab-separated with the following columns:

| Column | Description |
|--------|-------------|
| BC Cutoff | Backward Class cutoff score |
| OC Cutoff | Open Competition cutoff score |
| MBC Cutoff | Most Backward Class cutoff score |
| SC Cutoff | Scheduled Caste cutoff score |
| ST Cutoff | Scheduled Tribe cutoff score |
| Department | Engineering branch/department name |
| College Name | Full name of the institution |
| Counselling Code | Official TNEA counseling code |

### Sample Data Row

```
199.5	200	199.5	197.5	191.5	COMPUTER SCIENCE AND ENGINEERING	University Departments of Anna University Chennai - CEG Campus Sardar Patel Road Guindy Chennai 600 025	1
```

---

## 🔄 Updates

- **Last Updated:** January 2026
- **Data Source:** TNEA 2024 Official Cutoff Rankings
- **Total Colleges:** 3000+
- **Total Entries:** 3485 rows

---

## 🛠️ Related Tools

This data powers the **TNEA Cutoff Calculator** tool:
- Calculate your TNEA cutoff score
- Get estimated rank based on community
- Find eligible colleges with department filtering
- View college predictions based on your score

---

## 📝 License

This data is compiled from publicly available TNEA counseling information. Free to use for educational purposes.

---

## 🤝 Contributing

Found an error in the data? Want to add more information?

1. Fork this repository
2. Make your changes
3. Submit a pull request

---

## 📧 Contact

For questions or issues:
- Open an issue in this repository
- Visit: [Your Blog/Website]

---

## ⚡ Performance

- **File Size:** ~570 KB
- **Load Time:** < 1 second (via CDN)
- **Caching:** Automatic via jsDelivr
- **Availability:** 99.9% uptime

---

**Made with ❤️ for Tamil Nadu Engineering Students**
