<<<<<<< HEAD
# Mehroo Beauty Salon Website (سایت سالن زیبایی مه‌رو)

A minimal, responsive, right-to-left (RTL) Persian website for a fictional beauty salon. It is a single static HTML page with no framework and no build step. Built as a portfolio project.

## Features

- Persian language with full RTL layout
- Light, minimal design (white and beige) with automatic dark mode
- Sections: hero, services and prices, work gallery, team, customer reviews, booking form, contact and address
- Booking form with client-side validation (name, 11-digit mobile number starting with `09`, service). Persian digits are accepted.
- Responsive layout for phone, tablet and desktop
- Accessible basics: semantic HTML, visible keyboard focus, reduced-motion support

## Tech stack

- HTML5 and CSS3 (CSS variables, Grid, Flexbox)
- Vanilla JavaScript (form validation only)
- Vazirmatn font from Google Fonts (falls back to Tahoma)

## Project structure

```
.
├── salon.html   # the whole website (HTML + CSS + JS)
└── README.md
```

## How to run

1. Download `salon.html`.
2. Open it in any modern browser. No server or install is needed.

## Notes

- The salon name, team, prices, address and reviews are fictional sample data.
- The gallery uses colored placeholders. To use real photos, replace each `.tile` with an `<img>` and keep the `aspect-ratio: 1` rule.
- The booking form does not send data anywhere. To make it work, connect it to a backend or a form service (for example Formspree or your own API) inside the `submit` handler at the bottom of the file.

## Possible improvements

- Real photos in the gallery
- Backend for saving booking requests
- Online map for the address
- English version with a language switch

---

# توضیحات (فارسی)

وب‌سایت نمونه‌ی یک سالن زیبایی، کاملاً فارسی و راست‌به‌چپ، فقط با HTML و CSS و کمی JavaScript. بدون فریم‌ورک و بدون نیاز به build.

**امکانات:** طراحی مینیمال با رنگ‌های سفید و بژ، حالت تاریک خودکار، بخش‌های خدمات و قیمت‌ها، نمونه کارها، تیم، نظرات مشتریان، فرم رزرو نوبت (با اعتبارسنجی نام و شماره موبایل) و تماس و آدرس، و نمایش مناسب در موبایل.

**اجرا:** فایل `salon.html` را در مرورگر باز کنید.

**نکته:** همه‌ی اطلاعات (نام سالن، تیم، قیمت‌ها، آدرس و نظرات) فرضی است و فرم رزرو جایی داده ذخیره نمی‌کند.
=======
# Beauty-Salon-website
A minimal, responsive Persian (RTL) beauty salon website built with plain HTML, CSS and JavaScript. Includes services and prices, gallery, team, reviews and a booking form.
>>>>>>> 05c8d5650dc84dd348606fff02c7e7cbc50b3f8c
