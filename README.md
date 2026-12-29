# link
A link a demo no <!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Link Privacy Demo</title>
<meta name="claude:search" content="An educational demo showing what a browser shares when a page is opened. Tapping one button lists browser, device, language, time zone and screen size on screen.">
<style>
  body { font-family: sans-serif; max-width: 600px; margin: auto; padding: 20px; }
  button { padding: 12px 20px; font-size: 16px; }
  table { width: 100%; table-layout: fixed; }
  td { border-bottom: 1px solid #ccc; padding: 8px; vertical-align: top; overflow-wrap: anywhere; }
  td:first-child { width: 35%; font-weight: bold; }
</style>
</head>
<body>
  <h1>What can a link learn about you?</h1>
  <p>Educational demo. Nothing is saved or sent anywhere.</p>
  <button onclick="show()">See what I know about you</button>
  <table id="result"></table>

<script>
let timer;
function show() {
  render();
  clearInterval(timer);
  timer = setInterval(render, 1000);
}

function render() {
  const info = {
    "Online": navigator.onLine ? "Yes" : "No",
    "Browser and device": navigator.userAgent,
    "Language": navigator.language,
    "Time zone": Intl.DateTimeFormat().resolvedOptions().timeZone,
    "Screen size": screen.width + " x " + screen.height,
    "Time now (live)": new Date().toLocaleString(),
    "Came from": document.referrer || "Not available",
    "Tracking code in link": new URLSearchParams(location.search).get("id") || "None"
  };
  const table = document.getElementById("result");
  table.textContent = "";
  for (const [name, value] of Object.entries(info)) {
    const row = table.insertRow();
    row.insertCell().textContent = name;
    row.insertCell().textContent = value;
  }
}
</script>
</body>
</html>

