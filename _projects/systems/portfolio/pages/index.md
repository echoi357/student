---
layout: post
title: Portfolio Home
hide: true
show_reading_time: false
permalink: /
---
<script>
  window.location.replace({{ '/gamify' | relative_url | jsonify }});
<<<<<<< HEAD

  <h1>🎄 Christmas Clicker 🎄</h1>
  <p>Gifts: <strong id="gifts">0</strong></p>
  <button id="wrap">🎁 Wrap a gift</button>
  <button id="upgrade">🧤 Better mittens — 10 gifts</button>

  <style>
  h1 { color: #176b48; }
  button { margin: 0.4rem; padding: 0.7rem; cursor: pointer; }
  </style>

<script>
  let gifts = 0;
  let power = 1;
  let cost = 10;

  const count = document.getElementById("gifts");
  const upgrade = document.getElementById("upgrade");

  function update() {
    count.textContent = gifts;
    upgrade.textContent = `🧤 Better mittens — ${cost} gifts`;
    upgrade.disabled = gifts < cost;
  }

  document.getElementById("wrap").addEventListener("click", () => {
    gifts += power;
    update();
  });

  upgrade.addEventListener("click", () => {
    if (gifts < cost) return;
    gifts -= cost;
    power++;
    cost *= 2;
    update();
  });

  update();
</script>
```
=======
>>>>>>> upstream/main
</script>
