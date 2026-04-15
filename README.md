/* === GOJO FULL BLEND THEME === */

/* Background GIF */
body::before {
  content: "";
  position: fixed;
  inset: 0;
  background: url("PASTE_YOUR_GOJO_GIF_LINK_HERE") center/cover no-repeat;
  z-index: -2;
  filter: blur(6px) brightness(0.6) saturate(1.2);
}

/* Global overlay for smooth blending */
body::after {
  content: "";
  position: fixed;
  inset: 0;
  background: rgba(20, 10, 30, 0.55); /* purple tint like your example */
  z-index: -1;
}

/* Make ALL layers transparent */
.appMount-2yBXZl,
.bg-1QIAus,
.container-1NXEtd,
.chat-2ZfjoI,
.container-2o3qEW,
.members-3WRCEx,
.sidebar-1tnWFu,
.content-1jQy2l {
  background: transparent !important;
}

/* Panels (left sidebar, members, etc.) */
.sidebar-1tnWFu,
.members-3WRCEx,
.container-2o3qEW {
  background: rgba(15, 10, 25, 0.45) !important;
  backdrop-filter: blur(12px);
}

/* Chat area */
.chat-2ZfjoI {
  background: rgba(10, 5, 20, 0.35) !important;
  backdrop-filter: blur(10px);
}

/* Messages */
.message-2CShn3 {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
  padding: 6px;
  transition: 0.2s ease;
}

.message-2CShn3:hover {
  background: rgba(255, 255, 255, 0.08);
}

/* Top bar */
.title-31SJ6t,
.container-ZMc96U {
  background: rgba(15, 10, 25, 0.5) !important;
  backdrop-filter: blur(10px);
}

/* Input box */
.form-3gdLxP {
  background: rgba(15, 10, 25, 0.6) !important;
  backdrop-filter: blur(10px);
  border-radius: 12px;
}

/* Scrollbars (clean look) */
::-webkit-scrollbar {
  width: 6px;
}
::-webkit-scrollbar-thumb {
  background: rgba(200, 200, 255, 0.2);
  border-radius: 10px;
}

/* Remove harsh borders */
* {
  border: none !important;
}

/* Optional glow accents (Gojo vibe) */
:root {
  --brand-experiment: #9b6dff;
}
