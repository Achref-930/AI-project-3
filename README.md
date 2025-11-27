# Pricing Card Refactoring Project

This document outlines the changes made to the pricing card implementation, including the AI prompts used to guide the transformation from a static, buggy HTML file to a polished, reusable JavaScript component.

## AI Prompts Used

The following prompts were issued to the AI assistant to achieve the final result:

1.  **Bug Fixing & Layout Improvement:**
    > "identify and fix layout bugs"

2.  **Refactoring to Component:**
    > "Refactor it into a reusable component (e.g., Card(title, price, features))"

---

## Before Code (Initial State)

The initial code contained syntax errors (e.g., `box-shdow`, unclosed `<h2>`), poor layout (no centering, default fonts), and was hardcoded HTML.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.pricing {
width: 300px;
margin: auto;
background-color: #fff;
box-shdow: 0 0 10px #ccc;
padding: 10px;
text-align: left;
}

.title {
font-size: 22px;
font-weight: bold;
}

.price {
font-size: 18px;
color: green;
}

.features {
list-style: none;
padding-left: 0;
}

.features li {
padding: 4px;
border-bottom: 1px solid #eee;
}

.btn {
background: blue;
color: white;
padding: 10px 20px;
border: none;
margin-top: 10px;
}

.btn:hover {
background: darkblue;
}
</style>
</head>
<body>

<div class="pricing">
<h2 class="title">Basic Plan<h2>
<p class="price">$9.99 /month</p>

<ul class="features">
<li>1 GB Storage</li>
<li>Basic Support</li>
<li>All Core Features</li>
</ul>

<button class="btn">Start Trial</button>
</div>

</body>
</html>
```

---

## After Code (Final State)

The final code fixes the bugs, improves the design (centering, typography, spacing), and converts the card into a dynamic JavaScript function `createCard` for reusability.

```html
<!DOCTYPE html>
<html>
<head>
<style>
* {
  box-sizing: border-box;
}

body {
  font-family: sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  margin: 0;
  background-color: #f5f5f5;
}

.pricing {
width: 300px;
background-color: #fff;
box-shadow: 0 0 10px #ccc;
padding: 20px;
text-align: center;
border-radius: 8px;
margin: 10px;
}

.title {
font-size: 22px;
font-weight: bold;
}

.price {
font-size: 18px;
color: green;
}

.features {
list-style: none;
padding-left: 0;
}

.features li {
padding: 8px 0;
border-bottom: 1px solid #eee;
}

.features li:last-child {
border-bottom: none;
}

.btn {
background: blue;
color: white;
padding: 10px 20px;
border: none;
margin-top: 10px;
cursor: pointer;
border-radius: 4px;
width: 100%;
font-size: 16px;
}

.btn:hover {
background: darkblue;
}
</style>
</head>
<body>

<div id="card-container"></div>

<script>
function createCard(title, price, features) {
  const card = document.createElement('div');
  card.className = 'pricing';

  const titleEl = document.createElement('h2');
  titleEl.className = 'title';
  titleEl.textContent = title;

  const priceEl = document.createElement('p');
  priceEl.className = 'price';
  priceEl.textContent = price;

  const featuresEl = document.createElement('ul');
  featuresEl.className = 'features';
  
  features.forEach(feature => {
    const li = document.createElement('li');
    li.textContent = feature;
    featuresEl.appendChild(li);
  });

  const btn = document.createElement('button');
  btn.className = 'btn';
  btn.textContent = 'Start Trial';

  card.appendChild(titleEl);
  card.appendChild(priceEl);
  card.appendChild(featuresEl);
  card.appendChild(btn);

  return card;
}

const container = document.getElementById('card-container');
// Re-create the original card
container.appendChild(createCard(
  'Basic Plan', 
  '$9.99 /month', 
  ['1 GB Storage', 'Basic Support', 'All Core Features']
));
</script>

</body>
</html>
```
