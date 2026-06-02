# Pricing Plans Layout Page

A sleek, responsive, and modern pricing table component built entirely with semantic HTML5 and CSS Flexbox. This project demonstrates core CSS layout techniques, including precise element ordering, flex-basis sizing, and interactive user interface states.

---

## 🛠️ Tech Stack & Key Concepts

* **HTML5:** Structured with clean semantic tags (`<div class="pricing-container">`, `<div class="pricing-card">`, `<button>`).
* **CSS Flexbox:** Utilizes essential flex properties to control the axis, layout distribution, and responsiveness.
    * `display: flex` & `flex-wrap: wrap` for seamless multi-row or single-row stacking.
    * `flex: 0 0 200px` to maintain strict, uniform container dimensions.
    * `order` property manipulation to control layout sequencing independently of the HTML structure.
    * `flex-grow: 2` on the **Pro Plan** to visually emphasize it as the "featured" choice.

---

## ✨ Features

* **Responsive Flex Layout:** Cards automatically wrap and adjust based on the browser viewport width.
* **Micro-Interactions:** * Smooth lift effect (`translateY`) and soft shadow changes when hovering over pricing cards.
    * Dynamic background-color shifting on buttons (`#E6B800` hover state).
    * Tactile `active` scale effect when clicking subscription buttons.
* **Clean Typography:** Modern, highly readable sans-serif system font stack for an elegant UI feel.

---

## 📂 Project Structure

```text
├── index.html   # Main HTML document containing the pricing structure
└── styles.css   # Document styles, Flexbox layout logic, and animations
