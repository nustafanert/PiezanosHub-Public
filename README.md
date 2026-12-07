<p align="right">
  <a href="README-tr.md">🇹🇷 Türkçe</a> | 🇬🇧 <b>English</b>
</p>

<p align="center">
  <img src="assets/icon.jpg" width="110" alt="Piezano's Hub icon">
</p>

<h1 align="center">Piezano's Hub</h1>

<h4 align="center">Restaurant operations app built for Piezano's, an Italian restaurant in the United States.</h4>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="https://apps.apple.com/us/app/piezanos-hub/id6797128147">App Store</a>
</p>

> **Note:** This is a client project and the source code is private. This repository is a showcase of what the app does and how it was built.

## 📖 About

Piezano's Hub is the internal app that Piezano's employees and store managers use every day. It brings the restaurant's daily work into one place: weekly schedules, stock counts, cash tracking and supplier price comparison, across multiple store locations.

I designed and built the app end to end as a freelance developer: the Flutter app for iOS, Android and web, the Firebase backend, and the App Store release.

## 🚀 Features

*   **💲 Supplier Price Comparison:** Imports weekly price lists from Sysco, US Foods and Holt (CSV / Excel), matches the same product across vendors and shows the cheapest option and the estimated weekly savings. Orders can be exported per vendor.
*   **📦 Stock Count & Shortages:** Staff count stock item by item with auto-save. The app compares today's count with the previous one, marks items as low or out of stock and calculates how much to order.
*   **📊 Stock Analytics:** Usage compared to the previous day, min/max levels per item and a list of inactive or unused items.
*   **💵 Cash Tracking:** A bill counter for closing the register, saved per store and per day.
*   **🗓️ Shift Scheduling:** Weekly schedules with coverage rules (minimum staff per time slot), validation before publishing and export.
*   **📈 Revenue & Reports:** Daily overview of revenue and orders, with reports exported as PDF or Excel.
*   **👥 Roles & Approvals:** Separate views for staff and managers, user management and manager approval for new accounts.
*   **🏬 Multiple Locations:** Each store keeps its own stock, cash and schedule data.

## 📸 Screenshots

<p align="center">
  <img src="assets/hub.jpg" width="200" alt="Hub">
  &nbsp;
  <img src="assets/price-compare.jpg" width="200" alt="Price Comparison">
  &nbsp;
  <img src="assets/cash-tracking.jpg" width="200" alt="Cash Tracking">
</p>

<p align="center">
  <img src="assets/stock-count.jpg" width="200" alt="Stock Count">
  &nbsp;
  <img src="assets/stock-analytics.jpg" width="200" alt="Stock Analytics">
</p>

## 🛠 Tech Stack

*   **App:** Flutter & Dart (iOS, Android, Web)
*   **Backend:** Firebase Authentication, Cloud Firestore, Firebase Storage, Firebase Hosting
*   **State & Navigation:** Provider, go_router
*   **Data:** CSV and Excel import, PDF and Excel export

## 📲 Download

Available on the [App Store](https://apps.apple.com/us/app/piezanos-hub/id6797128147) for Piezano's employees.

---

<p align="center">Developed by <a href="https://www.linkedin.com/in/mustafa-mert-altınsoy-66aaa0333/">Mustafa Mert Altınsoy</a></p>
