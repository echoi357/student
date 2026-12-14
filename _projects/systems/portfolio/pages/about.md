---
<<<<<<< HEAD
layout: post 
show_reading_time: false
title: About
permalink: /about/
---

## As a conversation Starter
My name is Ethan and I am a student in CSSE.  A few hobbies I have it playing piano and fencing.  
Here is where i currently live.  

<!-- SECTION 1: Flag are made with JavaScript using Wikipedia images -->
<div id="grid_container"></div>

<script>
var outputElement = document.getElementById("grid_container");

// Clear the output
outputElement.innerHTML = '';

// Data array
const living_in_the_world = [
  {flag: "https://upload.wikimedia.org/wikipedia/commons/0/01/Flag_of_California.svg", greeting: "Hey", description: "California - since birth"}
  
  {flag: "https://upload.wikimedia.org/wikipedia/commons/0/09/Flag_of_South_Korea.svg", greeting: "anyohaseyo", description: "South Korea - this is where my family was born before they moved to the US"}
];

// Create grid container
const container = document.createElement('div');
container.id = 'grid_container';
container.style.display = 'grid';
container.style.gridTemplateColumns = 'repeat(auto-fill, minmax(150px, 1fr))';
container.style.gap = '10px';

// Loop through each location
for (const location of living_in_the_world) {
  // Create grid item
  const gridItem = document.createElement('div');
  gridItem.style.textAlign = 'center';
  
  // Create and add flag image
  const img = document.createElement('img');
  img.src = location.flag;
  img.alt = location.description + ' Flag';
  img.style.width = '100%';
  img.style.height = '100px';
  img.style.objectFit = 'contain';
  
  // Create description
  const description = document.createElement('p');
  description.textContent = location.description;
  description.style.margin = '5px 0';
  description.style.fontWeight = 'bold';
  
  // Create greeting
  const greeting = document.createElement('p');
  greeting.textContent = location.greeting;
  greeting.style.margin = '5px 0';
  greeting.style.fontStyle = 'italic';
  greeting.style.opacity = '0.7';
  
  // Add all elements to grid item
  gridItem.appendChild(img);
  gridItem.appendChild(description);
  gridItem.appendChild(greeting);
  
  // Add grid item to container
  container.appendChild(gridItem);
}

outputElement.appendChild(container);
</script>

---

<!-- SECTION 2: Journey descriptions are made with Markdown using emojis -->

### Journey through Life

Here is what I have been through so far
- 🏫 Elementry School in San Diego (CA), Stone Ranch ELementry
- 🏫 Middle School at Oak Valley Middle 
- 🏫 High School in San Diego (CA), Del Norte High
- Fencing in Los Angeles (CA)

### Culture, Family, and Fun

For me I like to go on runs, train for competitions, play card games iwth my little sister, and I also like to play piano and build legos on my free time.  
- My parents told me that I was Korean and sadly I can't find a family tree.
- In my family I have my parents, me and my younger sister, and my older sister who is in college now.
- The gallery of pics has some of my family, fun, and sport.
- I was born into christianity and is very faithful.

---

<!-- Section 3: Image Galley is made using Style and HTML and GitHub /images -->

<style>
    .image-gallery {
        display: flex;
        flex-wrap: nowrap;
        overflow-x: auto;
        gap: 10px;
        }

    .image-gallery img {
        max-height: 150px;
        object-fit: cover;
        border-radius: 5px;
    }
</style>

<!-- This grid_container class is used by CSS styling and the id is used by JavaScript connection -->
<div class="grid-container" id="grid_container">
    <!-- content will be added here by JavaScript -->
</div>

<div class="image-gallery">
  <img src="{{site.basurl}}/images/about/medal.jpg" alt="Image 1">
  <img src="{{site.basurl}}/images/about/friends.jpg" alt="Image 2">
  <img src="{{site.basurl}}/images/about/colection.jpg" alt="Image 3">
  <img src="{{site.basurl}}/images/about/Fam.jpg" alt="Image 4">
  <img src="{{site.basurl}}/images/about/dog.jpg" alt="Image 5">
</div>


<style>
.image-gallery {
  display: flex;
  flex-wrap: nowrap;
  overflow-x: auto;
  gap: 10px;
}

.image-gallery img {
  max-height: 150px;
  object-fit: cover;
  border-radius: 5px;
}
</style>
=======
layout: post
title: About
description: My name is John, often referred to as "Mr M(ort)" in my CompSci classes. I am primary author and keeper of these CompSci materials.
permalink: /about/
gallery_images:
  - missionary.jpg
  - john_tamara.jpg
  - tamara_fam.jpg
  - surf.jpg
  - john_lora.jpg
  - lora_fam.jpg
  - lora_fam2.jpg
  - pj_party.jpg
  - trent_family.png
  - claire.jpg
  - grandkids.jpg
  - farm.jpg
---

{% include projects/about/about-example.html %}
>>>>>>> upstream/main
