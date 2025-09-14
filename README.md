<h1 align="center">Movie Info Discord Bot</h1>
<p align="center">An officially verified Discord bot that lets you manage your favorite movies with MongoDB and fetch details directly from IMDB.</p>

<p align="center">
  <img src="2025-09-12 183514.png" alt="Movie Bot Preview" width="600"/> <br>
  <a href="https://discord.com/users/934189357693280366" target="_blank">Movie Bot</a>
</p>

---

<h2>Features</h2>
<ul>
  <li>Officially <strong>Discord verified bot</strong></li>
  <li>Add or remove movies from your personal favorites list (stored in <strong>MongoDB</strong>)</li>
  <li>Fetch detailed information about movies using <strong>OMDb API</strong></li>
  <li>Check IMDB ratings instantly</li>
</ul>

---

<h2>Setup</h2>
<ol>
  <li><strong>Clone the repo</strong>
    <pre><code>git clone https://github.com/hasaninciler/discord-movie-bot.git
cd movie-bot</code></pre>
  </li>
  <li><strong>Install dependencies</strong>
    <pre><code>npm install</code></pre>
  </li>
  <li><strong>Get an OMDb API Key</strong>
    <p>Register at <a href="http://www.omdbapi.com/" target="_blank">OMDb API</a> to get your free API key.</p>
    <p>Paste it inside <code>movie-info.js</code> like this:</p>
    <pre><code>const API_KEY = "your_api_key_here";</code></pre>
  </li>
  <li><strong>Run the bot</strong>
    <pre><code>node index.js</code></pre>
  </li>
</ol>

---

<h2>Note</h2>
<p>This project is built for fun and educational purposes. Make sure to keep your API key secure and do not expose it publicly.</p>

---

<h2>Contact</h2>
<p>If you have any questions or suggestions, feel free to reach me at <a href="mailto:incilerhasan@gmail.com">incilerhasan@gmail.com</a>.</p>
