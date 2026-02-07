<html><body>
<!--StartFragment--><html><head></head><body><h1>Technical Documentation</h1>
<p>Comprehensive technical documentation for developers and contributors.</p>
<h2>System Architecture</h2>
<p>Web Guide is built on Chrome's Manifest V3 architecture with three main components communicating via message passing and API calls.</p>
<h3>Architecture Overview</h3>
<pre><code>┌─────────────────────────────────────────────────────────────┐
│                         User Interface                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Popup UI (popup.html + popup.js)                   │   │
│  │  - Voice input (Web Speech API)                     │   │
│  │  - Voice output (Speech Synthesis)                  │   │
│  │  - Command processing                               │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                      Content Scripts                         │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  content.js                                          │   │
│  │  - PageExtractor: DOM analysis &amp; data extraction    │   │
│  │  - VisualGuide: Highlights, arrows, tooltips        │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                    Background Services                       │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  background.js (Service Worker)                      │   │
│  │  - Lifecycle management                              │   │
│  │  - Settings storage                                  │   │
│  │  - Chrome APIs access                                │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                     External Services                        │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Groq API (Llama)                                    │   │
│  │  - Page summarization                                │   │
│  │  - Natural language understanding                    │   │
│  │  - Element identification                            │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
</code></pre>
<h3>Component Table</h3>

Component | Technology | Purpose
-- | -- | --
Popup Script | JavaScript (ES6) | User interface, voice I/O, API orchestration
Content Script | JavaScript (ES6) | DOM extraction, visual guidance rendering
Background Script | Service Worker | Lifecycle, storage, future features
Groq API | Llama (LLM) | Natural language processing, intelligence


<h2>Development Tools</h2>
<h3>Debugging</h3>
<ol>
<li><strong>Popup Console</strong>: Right-click popup → Inspect</li>
<li><strong>Content Script</strong>: Right-click page → Inspect → Console tab</li>
<li><strong>Background Worker</strong>: chrome://extensions → Background Page</li>
</ol>
<h3>Testing</h3>
<pre><code class="language-bash"># No build step required
# Just reload extension after code changes

# In chrome://extensions:
1. Click reload icon on extension card
2. Refresh test webpage
3. Test functionality
</code></pre>
<h2>Extension APIs Used</h2>
<ul>
<li><code>chrome.runtime</code> - Messaging between components</li>
<li><code>chrome.tabs</code> - Current tab information</li>
<li><code>chrome.scripting</code> - Content script injection</li>
<li><code>chrome.storage</code> - User preferences</li>
<li>Web Speech API - Voice recognition</li>
<li>Speech Synthesis API - Text-to-speech</li>
</ul>
<hr>
<p><a>← Back to User Guide</a> | <a>Next: API Reference →</a></p></body></html><!--EndFragment-->
</body>
</html>