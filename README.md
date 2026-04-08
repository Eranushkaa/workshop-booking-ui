# UI/UX Enhancement of Workshop Booking Website

##  Project Overview

This project focuses on improving the user interface and user experience of the workshop booking website provided by FOSSEE. The goal was to enhance visual design, usability, responsiveness, and accessibility while keeping the original backend structure intact.

---

##  Design Principles

The following design principles guided the improvements:

* **Simplicity:** Designed a clean and minimal interface for better usability
* **Consistency:** Maintained uniform styling across buttons, typography, and layout
* **Visual Hierarchy:** Highlighted key sections such as hero, features, and call-to-action
* **Accessibility:** Ensured good contrast, readable fonts, and proper spacing
* **User Flow:** Created a clear navigation path from landing page to action

---

##  Responsiveness

* Implemented flexible layouts for mobile-first design
* Adjusted font sizes and spacing for smaller screens
* Ensured sections stack properly on mobile devices

---

##  Trade-offs (Design vs Performance)

* Avoided heavy animations to maintain fast load times
* Used simple CSS instead of adding large external libraries
* Focused on UI enhancement rather than backend changes

---

##  Challenges Faced

* Understanding the Django template structure
* Handling dynamic navigation (`{% for nav in navs %}`) during preview

**Solution:**

* Used temporary static navigation links for preview
* Replaced them with Django dynamic template tags before final submission

---

##  Improvements Made

* Redesigned navbar for better alignment and clarity
* Added a hero section for strong first impression
* Introduced feature cards (Learn, Practice, Grow)
* Added call-to-action (CTA) section
* Improved button styling and spacing
* Enhanced typography and color scheme
* Added favicon for better branding
* Included SEO meta tags for improved discoverability

---

## 📸 Screenshots

### Before UI
![Before](before.png)

### After UI
![After](after.png)
---

##  Setup Instructions

1. Clone the repository:

   ```
   git clone <your-repo-link>
   ```

2. Navigate to the project folder:

   ```
   cd workshop_booking
   ```

3. Run the Django server:

   ```
   python manage.py runserver
   ```

---

## 💡 Conclusion

This project focuses on enhancing usability, clarity, and visual appeal while maintaining performance and simplicity. The improvements aim to provide a better experience for students accessing the platform, especially on mobile devices.

