<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Bridal Concepts Uganda | Luxury Event Decoration</title>
    <link
      href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Lato:wght@300;400;700&display=swap"
      rel="stylesheet"
    />
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      :root {
        --emerald: #d4af37;
        --emerald-light: #f5d96d;
        --emerald-shine: #f7e39d;
        --emerald-gradient: linear-gradient(
          135deg,
          var(--emerald-shine),
          var(--emerald),
          var(--emerald-dark)
        );
        --mint: #f8d68d;
        --dark: #0a0a0a;
        --darker: #050505;
        --white: #ffffff;
        --emerald-dark: #8b6f16;
        --red: #dc143c;
      }

      body {
        font-family: "Lato", sans-serif;
        background-color: var(--darker);
        color: var(--white);
        line-height: 1.6;
        overflow-x: hidden;
      }

      /* Live Wallpaper Canvas */
      #liveWallpaper {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        z-index: -1;
        pointer-events: none;
      }

      /* Navigation */
      nav {
        position: fixed;
        width: 100%;
        top: 0;
        z-index: 1000;
        background: rgba(5, 5, 5, 0.9);
        backdrop-filter: blur(20px);
        border-bottom: 1px solid rgba(212, 175, 55, 0.2);
        padding: 0.8rem 5%;
        display: flex;
        justify-content: space-between;
        align-items: center;
        transition: all 0.3s;
      }

      .logo-container {
        display: flex;
        align-items: center;
        gap: 0.8rem;
      }

      .logo-img,
      .logo-svg {
        height: 45px;
        width: auto;
        filter: drop-shadow(0 0 10px rgba(212, 175, 55, 0.5));
        animation: pulseLogo 2s ease-in-out infinite;
      }

      @keyframes pulseLogo {
        0%,
        100% {
          filter: drop-shadow(0 0 10px rgba(212, 175, 55, 0.5));
        }
        50% {
          filter: drop-shadow(0 0 20px rgba(212, 175, 55, 0.8));
        }
      }

      .logo-text {
        font-family: "Playfair Display", serif;
        font-size: 1rem;
        font-weight: 700;
        background: var(--emerald-gradient);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        letter-spacing: 0.5px;
        text-transform: uppercase;
        text-shadow: 0 2px 8px rgba(212, 175, 55, 0.4);
        display: inline-block;
        white-space: nowrap;
        line-height: 1.1;
      }

      .nav-links {
        display: flex;
        gap: 2.5rem;
        list-style: none;
      }

      .nav-links a {
        color: var(--white);
        text-decoration: none;
        font-weight: 300;
        letter-spacing: 1.5px;
        font-size: 0.9rem;
        text-transform: uppercase;
        transition: all 0.3s;
        position: relative;
        padding: 0.5rem 0;
      }

      .nav-links a::after {
        content: "";
        position: absolute;
        bottom: 0;
        left: 0;
        width: 0;
        height: 2px;
        background: linear-gradient(
          90deg,
          var(--emerald-shine),
          var(--emerald),
          var(--emerald-dark)
        );
        transition: width 0.3s;
      }

      .nav-links a:hover::after,
      .nav-links a.active::after {
        width: 100%;
      }

      .nav-links a:hover,
      .nav-links a.active {
        color: var(--emerald);
      }

      .admin-nav-link {
        background: rgba(212, 175, 55, 0.12);
        border: 1px solid rgba(212, 175, 55, 0.25);
        padding: 0.35rem 0.7rem;
        border-radius: 999px;
        cursor: pointer;
      }

      .admin-login-overlay {
        position: fixed;
        inset: 0;
        background: rgba(2, 2, 2, 0.84);
        backdrop-filter: blur(8px);
        display: none;
        align-items: center;
        justify-content: center;
        padding: 1.5rem;
        z-index: 2200;
      }

      .admin-login-overlay.active {
        display: flex;
      }

      .admin-login-card,
      .admin-card {
        background: rgba(8, 8, 8, 0.96);
        border: 1px solid rgba(212, 175, 55, 0.26);
        border-radius: 18px;
        box-shadow: 0 20px 55px rgba(0, 0, 0, 0.3);
      }

      .admin-login-card {
        width: min(460px, 100%);
        padding: 1.6rem;
      }

      .admin-login-card h2,
      .admin-card h3 {
        color: var(--emerald);
        margin-bottom: 0.4rem;
      }

      .admin-login-card p,
      .admin-card p {
        color: rgba(255, 255, 255, 0.78);
        margin-bottom: 1rem;
      }

      .admin-login-card label {
        display: block;
        margin: 0.7rem 0 0.3rem;
        color: rgba(255, 255, 255, 0.92);
      }

      .admin-login-card input {
        width: 100%;
        border: 1px solid rgba(212, 175, 55, 0.35);
        border-radius: 10px;
        padding: 0.8rem 0.9rem;
        background: rgba(255, 255, 255, 0.06);
        color: var(--white);
      }

      .admin-login-card input:focus {
        outline: 2px solid rgba(212, 175, 55, 0.35);
        border-color: var(--emerald);
      }

      .admin-login-error {
        margin-top: 0.8rem;
        color: #ffb4a2;
        min-height: 1.2rem;
      }

      .admin-actions {
        display: flex;
        flex-wrap: wrap;
        gap: 0.7rem;
        margin-top: 1rem;
      }

      .admin-actions button,
      .admin-cancel-btn {
        border: none;
        border-radius: 999px;
        padding: 0.7rem 1rem;
        background: linear-gradient(
          135deg,
          var(--emerald),
          var(--emerald-dark)
        );
        color: var(--white);
        cursor: pointer;
        font-weight: 700;
      }

      .admin-cancel-btn {
        background: transparent;
        border: 1px solid rgba(255, 255, 255, 0.24);
      }

      .admin-dashboard {
        padding: 2rem 5% 4rem;
        min-height: 100vh;
      }

      .admin-card {
        background: rgba(255, 255, 255, 0.05);
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 18px;
        padding: 1.2rem;
        margin-top: 1rem;
      }

      /* Mobile Menu */
      .mobile-menu-btn {
        display: none;
        flex-direction: column;
        gap: 5px;
        cursor: pointer;
        z-index: 1001;
      }

      .mobile-menu-btn span {
        width: 30px;
        height: 2px;
        background: var(--emerald);
        transition: all 0.3s;
      }

      /* Page Container */
      .page {
        display: none;
        min-height: 100vh;
        padding-top: 80px;
        animation: fadeIn 0.6s ease;
      }

      .page.active {
        display: block;
      }

      .page-nav-controls {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 1rem;
        max-width: 1100px;
        margin: 2rem auto 0;
        padding: 0 5%;
      }

      .page-nav-btn {
        border: 1px solid rgba(43, 175, 118, 0.35);
        background: rgba(43, 175, 118, 0.16);
        color: var(--white);
        padding: 0.8rem 1rem;
        border-radius: 999px;
        cursor: pointer;
        font-weight: 600;
        transition: all 0.25s ease;
      }

      .page-nav-btn:hover {
        background: rgba(43, 175, 118, 0.28);
        transform: translateY(-2px);
      }

      .page-nav-btn:disabled {
        opacity: 0.45;
        cursor: not-allowed;
        transform: none;
      }

      .page-nav-title {
        color: rgba(255, 255, 255, 0.78);
        font-size: 0.95rem;
        letter-spacing: 0.2em;
        text-transform: uppercase;
      }

      .messages-inbox-page {
        padding: 2rem 5% 4rem;
      }

      .messages-inbox-header {
        text-align: center;
        margin-bottom: 2rem;
      }

      .messages-inbox-header h1 {
        font-family: "Playfair Display", serif;
        color: var(--emerald);
        margin: 0.6rem 0;
        font-size: 2rem;
      }

      .messages-inbox-header p {
        color: rgba(255, 255, 255, 0.8);
        max-width: 760px;
        margin: 0 auto;
      }

      .messages-inbox-shell {
        display: grid;
        grid-template-columns: minmax(280px, 340px) 1fr;
        gap: 1.2rem;
        align-items: start;
      }

      .messages-inbox-sidebar,
      .messages-inbox-main {
        background: rgba(255, 255, 255, 0.06);
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 18px;
        padding: 1.2rem;
        box-shadow: 0 12px 28px rgba(0, 0, 0, 0.18);
      }

      .messages-inbox-stats {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 0.8rem;
        margin-bottom: 1rem;
      }

      .stat-card {
        background: rgba(0, 0, 0, 0.25);
        border: 1px solid rgba(212, 175, 55, 0.18);
        border-radius: 12px;
        padding: 0.9rem;
        text-align: center;
      }

      .stat-card strong {
        display: block;
        font-size: 1.2rem;
        color: var(--emerald);
      }

      .stat-card span {
        color: rgba(255, 255, 255, 0.7);
        font-size: 0.9rem;
      }

      .messages-inbox-compose h3,
      .messages-inbox-main h3 {
        color: var(--emerald);
        margin-bottom: 0.8rem;
      }

      .messages-inbox-compose label {
        display: block;
        margin: 0.6rem 0 0.3rem;
        font-size: 0.92rem;
        color: rgba(255, 255, 255, 0.85);
      }

      .messages-inbox-compose input,
      .messages-inbox-compose textarea {
        width: 100%;
        padding: 0.75rem 0.8rem;
        border-radius: 10px;
        border: 1px solid rgba(212, 175, 55, 0.24);
        background: rgba(255, 255, 255, 0.08);
        color: var(--white);
      }

      .messages-inbox-compose textarea {
        min-height: 120px;
        resize: vertical;
      }

      .messages-inbox-compose button {
        margin-top: 0.8rem;
        width: 100%;
        border: none;
        background: linear-gradient(
          135deg,
          var(--emerald),
          var(--emerald-dark)
        );
        color: var(--white);
        padding: 0.8rem 1rem;
        border-radius: 999px;
        font-weight: 700;
        cursor: pointer;
      }

      .message-tabs {
        display: flex;
        gap: 0.6rem;
        margin-bottom: 1rem;
      }

      .message-tab {
        border: 1px solid rgba(212, 175, 55, 0.22);
        background: rgba(255, 255, 255, 0.06);
        color: rgba(255, 255, 255, 0.8);
        padding: 0.65rem 1rem;
        border-radius: 999px;
        cursor: pointer;
      }

      .message-tab.active {
        background: linear-gradient(
          135deg,
          var(--emerald),
          var(--emerald-dark)
        );
        color: var(--white);
      }

      .messages-inbox-list {
        display: flex;
        flex-direction: column;
        gap: 0.8rem;
      }

      .inbox-card {
        background: rgba(0, 0, 0, 0.22);
        border: 1px solid rgba(212, 175, 55, 0.18);
        border-radius: 14px;
        padding: 0.9rem 1rem;
        cursor: pointer;
      }

      .inbox-card.unread {
        border-color: rgba(212, 175, 55, 0.6);
        box-shadow: 0 0 0 1px rgba(212, 175, 55, 0.15) inset;
      }

      .inbox-card-top {
        display: flex;
        justify-content: space-between;
        gap: 0.6rem;
        margin-bottom: 0.35rem;
      }

      .inbox-card strong {
        color: var(--emerald-shine);
      }

      .inbox-card small {
        color: rgba(255, 255, 255, 0.65);
      }

      .inbox-card p {
        color: rgba(255, 255, 255, 0.8);
        margin: 0.35rem 0 0;
      }

      .empty-inbox {
        padding: 1rem;
        border: 1px dashed rgba(212, 175, 55, 0.25);
        border-radius: 12px;
        color: rgba(255, 255, 255, 0.7);
        text-align: center;
      }

      .rental-page {
        padding: 2rem 5% 5rem;
      }

      .rental-preview-section {
        padding: 2rem 5% 3rem;
      }

      .rental-preview-card {
        background: rgba(255, 255, 255, 0.05);
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 20px;
        padding: 1.5rem;
        max-width: 900px;
        margin: 0 auto;
        box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
      }

      .rental-preview-card h2 {
        color: var(--emerald);
        font-family: "Playfair Display", serif;
        margin-bottom: 0.6rem;
      }

      .rental-preview-card ul {
        margin: 1rem 0 1rem 1.2rem;
        color: rgba(255, 255, 255, 0.8);
      }

      .rental-preview-card button {
        border: none;
        background: linear-gradient(
          135deg,
          var(--emerald),
          var(--emerald-dark)
        );
        color: var(--white);
        padding: 0.8rem 1.2rem;
        border-radius: 999px;
        font-weight: 700;
        cursor: pointer;
      }

      .rental-hero {
        text-align: center;
        margin-bottom: 2.5rem;
      }

      .rental-hero h1 {
        font-family: "Playfair Display", serif;
        font-size: 2.5rem;
        color: var(--emerald);
        margin-bottom: 0.8rem;
      }

      .rental-hero p {
        color: rgba(255, 255, 255, 0.8);
        max-width: 800px;
        margin: 0 auto;
      }

      .rental-grid {
        display: grid;
        gap: 1rem;
        margin-bottom: 2rem;
      }

      .rental-category {
        background: rgba(255, 255, 255, 0.05);
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 18px;
        padding: 1rem 1.2rem;
        box-shadow: 0 12px 28px rgba(0, 0, 0, 0.18);
      }

      .rental-category-header {
        width: 100%;
        background: transparent;
        border: none;
        color: var(--white);
        text-align: left;
        display: flex;
        justify-content: space-between;
        align-items: center;
        cursor: pointer;
        padding: 0;
      }

      .rental-category-header strong {
        color: var(--emerald);
        font-size: 1.1rem;
        display: block;
      }

      .rental-range {
        display: inline-block;
        color: var(--emerald-shine);
        font-size: 0.95rem;
        margin-top: 0.2rem;
      }

      .rental-toggle {
        color: var(--emerald);
        font-size: 1.4rem;
        font-weight: 700;
      }

      .rental-category-body {
        display: block;
        margin-top: 1rem;
      }

      .rental-category p {
        color: rgba(255, 255, 255, 0.75);
        margin-bottom: 0.9rem;
      }

      .rental-option-list {
        display: grid;
        gap: 0.7rem;
      }

      .rental-option-controls {
        display: grid;
        gap: 1rem;
        padding: 1rem 1.1rem;
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 14px;
        background: rgba(0, 0, 0, 0.2);
        position: relative;
      }

      .rental-option-controls label {
        display: grid;
        gap: 0.45rem;
        color: rgba(255, 255, 255, 0.9);
        font-size: 0.95rem;
      }

      .rental-option-controls input,
      .rental-option-controls select {
        width: 100%;
        padding: 0.8rem 0.9rem;
        border-radius: 10px;
        border: 1px solid rgba(212, 175, 55, 0.25);
        background: rgba(255, 255, 255, 0.08);
        color: var(--white);
      }

      .rental-custom-price {
        margin-top: 0.15rem;
        font-size: 0.92rem;
      }

      .rental-selected-price {
        margin-top: 0.6rem;
        padding: 0.8rem 1rem;
        border-radius: 10px;
        background: rgba(43, 175, 118, 0.16);
        border: 1px solid rgba(43, 175, 118, 0.35);
        color: #b7f2d2;
        font-size: 0.92rem;
        font-weight: 600;
        display: inline-block;
        transition: all 0.25s ease;
        position: sticky;
        top: 1rem;
        z-index: 2;
        width: 100%;
      }

      .rental-option {
        border: 1px solid rgba(212, 175, 55, 0.25);
        background: rgba(0, 0, 0, 0.25);
        color: var(--white);
        padding: 0.8rem 1rem;
        border-radius: 12px;
        text-align: left;
        cursor: pointer;
        transition: all 0.3s ease;
      }

      .rental-selected-price {
        margin-top: 0.6rem;
        padding: 0.8rem 1rem;
        border-radius: 10px;
        background: rgba(43, 175, 118, 0.16);
        border: 1px solid rgba(43, 175, 118, 0.35);
        color: #b7f2d2;
        font-size: 0.92rem;
        font-weight: 600;
        display: inline-block;
        transition: all 0.25s ease;
      }

      .rental-selected-price.selected {
        background: linear-gradient(
          135deg,
          rgba(212, 175, 55, 0.28),
          rgba(255, 215, 100, 0.14)
        );
        border-color: rgba(212, 175, 55, 0.7);
        color: #fff5bf;
        box-shadow: 0 0 18px rgba(212, 175, 55, 0.22);
        backdrop-filter: blur(8px);
        -webkit-backdrop-filter: blur(8px);
      }

      .rental-selected-price.empty {
        background: rgba(255, 255, 255, 0.06);
        border-color: rgba(212, 175, 55, 0.2);
        color: rgba(255, 255, 255, 0.7);
        box-shadow: none;
      }

      .rental-option:hover,
      .rental-option.active {
        border-color: var(--emerald);
        background: rgba(212, 175, 55, 0.16);
        transform: translateY(-2px);
      }

      .rental-summary {
        background: rgba(212, 175, 55, 0.08);
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 20px;
        padding: 1.5rem;
        margin-bottom: 2rem;
      }

      .rental-summary h3 {
        color: var(--emerald);
        margin-bottom: 0.8rem;
      }

      .rental-form {
        display: grid;
        gap: 1rem;
        max-width: 700px;
      }

      .rental-form input,
      .rental-form textarea {
        width: 100%;
        padding: 0.9rem 1rem;
        border-radius: 12px;
        border: 1px solid rgba(212, 175, 55, 0.25);
        background: rgba(255, 255, 255, 0.06);
        color: var(--white);
      }

      .rental-form textarea {
        min-height: 100px;
        resize: vertical;
      }

      .rental-form button {
        border: none;
        background: linear-gradient(
          135deg,
          var(--emerald),
          var(--emerald-dark)
        );
        color: var(--white);
        padding: 0.95rem 1.3rem;
        border-radius: 999px;
        font-weight: 700;
        cursor: pointer;
      }

      .rental-message {
        color: var(--emerald-shine);
        margin-top: 0.5rem;
      }

      @keyframes fadeIn {
        from {
          opacity: 0;
          transform: translateY(20px);
        }
        to {
          opacity: 1;
          transform: translateY(0);
        }
      }

      /* HOME PAGE */
      .home-page {
        padding-top: 0;
      }

      .hero-cinematic {
        height: 100vh;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        text-align: center;
        position: relative;
        overflow: hidden;
        background: #000;
      }

      .hero-slider {
        position: absolute;
        inset: 0;
        display: grid;
      }

      .hero-slide {
        position: absolute;
        inset: 0;
        background-size: cover;
        background-position: center center;
        opacity: 0;
        transition: opacity 1.2s ease;
        z-index: 0;
      }

      .hero-slide.active {
        opacity: 1;
      }

      .slide-overlay {
        position: absolute;
        inset: 0;
        background: linear-gradient(
          180deg,
          rgba(0, 0, 0, 0.26) 0%,
          rgba(0, 0, 0, 0.74) 100%
        );
      }

      .hero-cinematic::before {
        content: "";
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: radial-gradient(
          ellipse at center,
          transparent 0%,
          rgba(5, 5, 5, 0.8) 100%
        );
        z-index: 1;
      }

      .hero-content {
        position: relative;
        z-index: 2;
        max-width: 900px;
        padding: 2rem;
      }

      .hero-slide-nav {
        position: absolute;
        bottom: 28px;
        left: 50%;
        transform: translateX(-50%);
        display: flex;
        gap: 10px;
        z-index: 3;
      }

      .slide-dot {
        width: 12px;
        height: 12px;
        border-radius: 50%;
        border: 2px solid rgba(255, 255, 255, 0.8);
        background: transparent;
        cursor: pointer;
        transition:
          transform 0.3s ease,
          background 0.3s ease,
          border-color 0.3s ease;
      }

      .slide-dot.active {
        background: var(--emerald-gradient);
        border-color: var(--emerald);
        transform: scale(1.05);
      }

      @media (max-width: 768px) {
        nav {
          padding: 0.8rem 2%;
          flex-wrap: wrap;
        }

        .logo-container {
          gap: 0.5rem;
        }

        .logo-img,
        .logo-svg {
          height: 38px;
        }

        .logo-text {
          font-size: 1.25rem;
          letter-spacing: 0.4px;
          white-space: normal;
          max-width: 60vw;
          line-height: 1.1;
          word-break: break-word;
        }

        .hero-title {
          font-size: 3rem;
        }

        .hero-slogan {
          font-size: 1.4rem;
        }

        .hero-tagline {
          font-size: 1rem;
        }

        .hero-cta {
          padding: 1rem 2rem;
          font-size: 1rem;
        }
      }

      .hero-title {
        font-family: "Playfair Display", serif;
        font-size: 5rem;
        font-weight: 700;
        margin-bottom: 0.5rem;
        background: linear-gradient(
          135deg,
          var(--emerald) 0%,
          var(--mint) 50%,
          var(--emerald) 100%
        );
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        background-clip: text;
        letter-spacing: 0.5px;
        text-transform: uppercase;
        animation: shimmer 3s linear infinite;
        background-size: 200% auto;
      }

      @keyframes shimmer {
        0% {
          background-position: -200% center;
        }
        100% {
          background-position: 200% center;
        }
      }

      .hero-slogan {
        font-family: "Playfair Display", serif;
        font-size: 1.8rem;
        color: var(--red);
        margin-bottom: 1.5rem;
        letter-spacing: 6px;
        text-transform: lowercase;
      }

      .hero-tagline {
        font-size: 1.3rem;
        color: rgba(255, 255, 255, 0.8);
        margin-bottom: 3rem;
        font-weight: 300;
        max-width: 600px;
        margin-left: auto;
        margin-right: auto;
      }

      .hero-cta {
        display: inline-flex;
        align-items: center;
        gap: 1rem;
        padding: 1.2rem 3rem;
        background: linear-gradient(135deg, var(--emerald), var(--mint));
        color: var(--dark);
        text-decoration: none;
        font-weight: 700;
        letter-spacing: 2px;
        border-radius: 50px;
        transition: all 0.4s;
        box-shadow: 0 10px 40px rgba(212, 175, 55, 0.4);
        font-size: 1.1rem;
        border: 2px solid transparent;
      }

      .hero-cta:hover {
        transform: translateY(-5px);
        box-shadow: 0 20px 60px rgba(212, 175, 55, 0.6);
        border-color: var(--mint);
      }

      .hero-decoration-top,
      .hero-decoration-middle,
      .hero-decoration-bottom {
        font-size: 1.5rem;
        color: var(--emerald);
        text-align: center;
        margin: 1rem 0;
        letter-spacing: 1rem;
        opacity: 0.8;
      }

      .hero-decoration-middle {
        font-size: 1.2rem;
        margin: 0.5rem 0 1rem 0;
      }

      .hero-decoration-bottom {
        font-size: 1rem;
        margin: 1.5rem 0;
        letter-spacing: 0.5rem;
      }

      /* Decorative Elements */
      .section-decoration {
        font-size: 1.5rem;
        color: var(--emerald);
        text-align: center;
        margin: 1rem 0;
        letter-spacing: 1rem;
        opacity: 0.8;
      }

      .text-decoration {
        font-size: 2rem;
        color: var(--emerald);
        text-align: center;
        margin: 1rem 0;
        opacity: 0.6;
      }

      .text-divider {
        font-size: 1rem;
        color: var(--emerald);
        text-align: center;
        margin: 1.5rem 0;
        letter-spacing: 0.5rem;
        opacity: 0.7;
      }

      /* Decorative Borders */
      .service-price-card,
      .pricing-card,
      .booking-container {
        position: relative;
      }

      .service-price-card::before,
      .booking-container::before,
      .service-price-card::after,
      .pricing-card::after,
      .booking-container::after {
        content: none;
        display: none;
      }

      .footer-decoration {
        font-size: 1.2rem;
        color: var(--emerald);
        text-align: center;
        margin: 1rem 0;
        letter-spacing: 0.8rem;
        opacity: 0.6;
      }

      .nav-decoration {
        display: none;
        color: var(--emerald);
        margin: 0 0.3rem;
        opacity: 0.7;
        font-size: 0.9rem;
      }

      .hero-decoration-top,
      .hero-decoration-middle,
      .hero-decoration-bottom,
      .section-decoration,
      .text-decoration,
      .text-divider,
      .footer-decoration,
      .whatsapp-decoration {
        display: none;
      }

      .whatsapp-decoration {
        display: none;
        color: var(--emerald);
        font-size: 1.2rem;
        text-align: center;
        margin: 0.2rem 0;
        opacity: 0.8;
      }

      .scroll-indicator {
        position: absolute;
        bottom: 40px;
        left: 50%;
        transform: translateX(-50%);
        animation: bounce 2s infinite;
        z-index: 2;
      }

      .scroll-indicator svg {
        width: 30px;
        height: 30px;
        fill: var(--emerald);
      }

      @keyframes bounce {
        0%,
        100% {
          transform: translateX(-50%) translateY(0);
        }
        50% {
          transform: translateX(-50%) translateY(-10px);
        }
      }

      /* Pricing Preview Section on Home */
      .pricing-preview {
        position: relative;
        padding: 6rem 5%;
        background: linear-gradient(
          180deg,
          transparent 0%,
          rgba(10, 10, 10, 0.95) 100%
        );
        overflow: hidden;
      }

      .pricing-preview::before {
        content: "";
        position: absolute;
        inset: 0;
        background:
          linear-gradient(
            180deg,
            rgba(5, 5, 5, 0.45) 0%,
            rgba(5, 5, 5, 0.8) 100%
          ),
          url("https://i.ibb.co/jPsYqmrV/452d60543e4820532aea3081f0483b26.jpg")
            center/cover no-repeat;
        z-index: 0;
      }

      .pricing-preview .section-decoration,
      .pricing-preview .section-header,
      .pricing-preview .pricing-cards {
        position: relative;
        z-index: 1;
      }

      .pricing-cards {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 2rem;
        max-width: 1200px;
        margin: 3rem auto 0;
      }

      .pricing-card {
        background: rgba(255, 255, 255, 0.03);
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 20px;
        padding: 2.5rem 2rem;
        text-align: center;
        transition: all 0.4s;
        backdrop-filter: blur(10px);
        position: relative;
        overflow: hidden;
      }

      .pricing-card::before {
        content: "";
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        height: 4px;
        background: linear-gradient(90deg, var(--emerald), var(--mint));
        opacity: 0;
        transition: opacity 0.3s;
      }

      .pricing-card:hover::before {
        opacity: 1;
      }

      .pricing-card:hover {
        transform: translateY(-10px);
        border-color: var(--emerald);
        box-shadow: 0 20px 40px rgba(212, 175, 55, 0.2);
      }

      .pricing-card.featured {
        border-color: var(--emerald);
        transform: scale(1.05);
      }

      .pricing-card.featured::before {
        opacity: 1;
      }

      .pricing-tier {
        font-family: "Playfair Display", serif;
        font-size: 1.5rem;
        color: var(--mint);
        margin-bottom: 0.5rem;
      }

      .pricing-card.featured .pricing-tier {
        color: var(--emerald);
      }

      .pricing-amount {
        font-size: 2.5rem;
        font-weight: 700;
        color: var(--white);
        margin-bottom: 0.5rem;
      }

      .pricing-amount span {
        font-size: 0.9rem;
        color: rgba(255, 255, 255, 0.6);
        display: block;
        font-weight: 400;
      }

      .pricing-desc {
        color: rgba(255, 255, 255, 0.7);
        font-size: 0.9rem;
        margin-bottom: 1.5rem;
      }

      .view-details-btn {
        display: inline-block;
        padding: 0.8rem 1.5rem;
        background: transparent;
        border: 1px solid var(--emerald);
        color: var(--emerald);
        text-decoration: none;
        border-radius: 25px;
        font-size: 0.9rem;
        transition: all 0.3s;
      }

      .view-details-btn:hover {
        background: var(--emerald-gradient);
        color: var(--dark);
      }

      /* ABOUT PAGE */
      .about-page {
        background: linear-gradient(
          135deg,
          rgba(10, 10, 10, 0.95),
          rgba(5, 5, 5, 0.98)
        );
      }

      .about-hero {
        min-height: 60vh;
        display: flex;
        align-items: center;
        justify-content: center;
        text-align: center;
        padding: 4rem 2rem;
        position: relative;
      }

      .about-hero-content h1 {
        font-family: "Playfair Display", serif;
        font-size: 4rem;
        color: var(--emerald);
        margin-bottom: 1rem;
      }

      .about-hero-content p {
        font-size: 1.3rem;
        color: rgba(255, 255, 255, 0.8);
        max-width: 700px;
      }

      .about-content-split {
        display: grid;
        grid-template-columns: 1fr 1fr;
        min-height: 80vh;
      }

      .about-image-side {
        background:
          linear-gradient(
            135deg,
            rgba(10, 10, 10, 0.75),
            rgba(20, 20, 20, 0.85)
          ),
          url("https://images.unsplash.com/photo-1519225421980-715cb0215aed?auto=format&fit=crop&w=1200&q=80")
            center/cover no-repeat;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 4rem;
        position: relative;
        overflow: hidden;
      }

      .about-image-side::before {
        content: "";
        position: absolute;
        width: 300px;
        height: 300px;
        border: 2px solid var(--emerald);
        border-radius: 50%;
        animation: rotate 20s linear infinite;
        opacity: 0.3;
      }

      .about-logo-large {
        width: 250px;
        filter: drop-shadow(0 0 40px rgba(212, 175, 55, 0.5));
        z-index: 2;
      }

      @keyframes rotate {
        from {
          transform: rotate(0deg);
        }
        to {
          transform: rotate(360deg);
        }
      }

      .about-text-side {
        padding: 4rem;
        display: flex;
        flex-direction: column;
        justify-content: center;
      }

      .about-text-side h2 {
        font-family: "Playfair Display", serif;
        font-size: 2.5rem;
        color: var(--emerald);
        margin-bottom: 2rem;
      }

      .about-text-side p {
        color: rgba(255, 255, 255, 0.85);
        font-size: 1.1rem;
        line-height: 1.9;
        margin-bottom: 1.5rem;
      }

      .stats-row {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 2rem;
        margin-top: 3rem;
        padding-top: 3rem;
        border-top: 1px solid rgba(212, 175, 55, 0.2);
      }

      .stat-item {
        text-align: center;
      }

      .stat-number {
        font-family: "Playfair Display", serif;
        font-size: 3rem;
        color: var(--emerald);
        display: block;
      }

      .stat-label {
        color: rgba(255, 255, 255, 0.7);
        font-size: 0.9rem;
        text-transform: uppercase;
        letter-spacing: 2px;
      }

      /* TEAM PAGE */
      .team-page {
        background: linear-gradient(
          135deg,
          rgba(10, 10, 10, 0.95),
          rgba(5, 5, 5, 0.98)
        );
      }

      .team-hero {
        min-height: 50vh;
        display: flex;
        align-items: center;
        justify-content: center;
        text-align: center;
        padding: 4rem 2rem;
        position: relative;
        background:
          linear-gradient(
            135deg,
            rgba(10, 10, 10, 0.72),
            rgba(20, 20, 20, 0.82)
          ),
          url("https://i.ibb.co/ksQpztT2/f30a26ce7a5d999ff1186eb788c5006a.png")
            center/cover no-repeat;
        overflow: hidden;
      }

      .team-hero-content h1 {
        font-family: "Playfair Display", serif;
        font-size: 4rem;
        color: var(--emerald);
        margin-bottom: 1rem;
      }

      .team-hero-content p {
        font-size: 1.3rem;
        color: rgba(255, 255, 255, 0.8);
        max-width: 700px;
      }

      .team-content {
        max-width: 1400px;
        margin: 0 auto;
        padding: 4rem 5%;
      }

      .gallery-page {
        background:
          linear-gradient(rgba(6, 6, 6, 0.88), rgba(0, 0, 0, 0.96)),
          url("https://images.unsplash.com/photo-1494526585095-c41746248156?auto=format&fit=crop&w=1400&q=80")
            center/cover no-repeat;
        min-height: 100vh;
        padding: 6rem 5% 4rem;
      }

      .gallery-header {
        text-align: center;
        color: #ffffff;
        margin-bottom: 3rem;
      }

      .gallery-header h1 {
        font-family: "Playfair Display", serif;
        font-size: 3.5rem;
        color: var(--emerald);
        margin-bottom: 1rem;
      }

      .gallery-header p {
        color: rgba(255, 255, 255, 0.8);
        font-size: 1.1rem;
        max-width: 720px;
        margin: 0 auto;
      }

      .gallery-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
        gap: 1.5rem;
      }

      .gallery-card {
        position: relative;
        overflow: hidden;
        border-radius: 25px;
        border: 1px solid rgba(255, 255, 255, 0.12);
        box-shadow: 0 20px 60px rgba(0, 0, 0, 0.35);
      }

      .gallery-card img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        display: block;
        transition: transform 0.3s ease;
        -webkit-user-drag: none;
        user-drag: none;
        -webkit-user-select: none;
        -moz-user-select: none;
        -ms-user-select: none;
        user-select: none;
      }

      .gallery-card:hover img {
        transform: scale(1.05);
      }

      .gallery-card img:hover {
        cursor: default;
      }

      .gallery-card::after {
        content: "";
        position: absolute;
        inset: 0;
        background: linear-gradient(
          180deg,
          rgba(0, 0, 0, 0) 0%,
          rgba(5, 5, 5, 0.65) 100%
        );
      }

      .gallery-caption {
        position: absolute;
        left: 1.5rem;
        bottom: 1.5rem;
        color: #ffffff;
        z-index: 2;
        font-family: "Playfair Display", serif;
        font-size: 1.25rem;
        letter-spacing: 0.5px;
      }

      .team-intro {
        text-align: center;
        margin-bottom: 4rem;
        max-width: 800px;
        margin-left: auto;
        margin-right: auto;
        padding: 3rem 2rem;
        background:
          linear-gradient(135deg, rgba(10, 10, 10, 0.6), rgba(20, 20, 20, 0.8)),
          url("https://i.ibb.co/4w7FpzWT/d2887bf7a6e9986b3d3c1c0f4e0799fe.webp")
            center/cover no-repeat;
        background-clip: padding-box;
        border: 1px solid rgba(212, 175, 55, 0.25);
        box-shadow: 0 20px 60px rgba(0, 0, 0, 0.28);
        position: relative;
        overflow: hidden;
      }

      .team-intro h2 {
        font-family: "Playfair Display", serif;
        font-size: 2.5rem;
        color: var(--emerald);
        margin-bottom: 2rem;
      }

      .team-intro p {
        color: rgba(255, 255, 255, 0.85);
        font-size: 1.1rem;
        line-height: 1.8;
        margin-bottom: 1.5rem;
      }

      .team-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
        gap: 3rem;
        margin-bottom: 4rem;
      }

      .team-member {
        background: rgba(255, 255, 255, 0.02);
        border-radius: 15px;
        overflow: hidden;
        border: 1px solid rgba(212, 175, 55, 0.1);
        transition: all 0.3s ease;
        position: relative;
      }

      .team-member:hover {
        transform: translateY(-10px);
        box-shadow: 0 20px 40px rgba(212, 175, 55, 0.1);
        border-color: rgba(212, 175, 55, 0.3);
      }

      .member-photo {
        position: relative;
        overflow: hidden;
        height: 300px;
      }

      .member-photo img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        transition: transform 0.3s ease;
      }

      .team-member:hover .member-photo img {
        transform: scale(1.05);
      }

      .member-overlay {
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        bottom: 0;
        background: rgba(212, 175, 55, 0.8);
        display: flex;
        align-items: center;
        justify-content: center;
        opacity: 0;
        transition: opacity 0.3s ease;
      }

      .team-member:hover .member-overlay {
        opacity: 1;
      }

      .member-social {
        display: flex;
        gap: 1rem;
      }

      .social-link {
        color: var(--dark);
        font-size: 1.5rem;
        text-decoration: none;
        padding: 0.5rem;
        border-radius: 50%;
        background: var(--white);
        transition: all 0.3s ease;
      }

      .social-link:hover {
        transform: scale(1.1);
        background: var(--emerald);
        color: var(--dark);
      }

      .member-info {
        padding: 2rem;
      }

      .member-info h3 {
        font-family: "Playfair Display", serif;
        font-size: 1.5rem;
        color: var(--emerald);
        margin-bottom: 0.5rem;
      }

      .member-role {
        color: var(--mint);
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 1px;
        font-size: 0.9rem;
        margin-bottom: 1rem;
        display: block;
      }

      .member-bio {
        color: rgba(255, 255, 255, 0.8);
        font-size: 0.95rem;
        line-height: 1.6;
        margin-bottom: 1.5rem;
      }

      .member-contact {
        display: flex;
        flex-direction: column;
        gap: 0.5rem;
      }

      .member-contact span {
        color: rgba(255, 255, 255, 0.7);
        font-size: 0.85rem;
      }

      .team-cta {
        text-align: center;
        padding: 4rem 2rem;
        background: rgba(212, 175, 55, 0.05);
        border-radius: 15px;
        margin-top: 4rem;
      }

      .team-cta h2 {
        font-family: "Playfair Display", serif;
        font-size: 2.5rem;
        color: var(--emerald);
        margin-bottom: 1.5rem;
      }

      .team-cta p {
        color: rgba(255, 255, 255, 0.85);
        font-size: 1.1rem;
        line-height: 1.8;
        max-width: 600px;
        margin: 0 auto 2rem;
      }

      .cta-button {
        display: inline-block;
        background: linear-gradient(135deg, var(--emerald), var(--mint));
        color: var(--dark);
        padding: 1rem 2rem;
        border-radius: 25px;
        text-decoration: none;
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 1px;
        transition: all 0.3s ease;
        margin-top: 1rem;
      }

      .cta-button:hover {
        transform: translateY(-3px);
        box-shadow: 0 10px 25px rgba(212, 175, 55, 0.3);
      }

      /* SERVICES PAGE with VISIBLE PRICES */
      .services-page {
        background: var(--dark);
      }

      .services-hero {
        text-align: center;
        padding: 5rem 2rem;
      }

      .tents-page .services-hero {
        background:
          linear-gradient(rgba(5, 5, 5, 0.65), rgba(5, 5, 5, 0.65)),
          url("https://i.ibb.co/WW4zcdMJ/1259-202102200953564820.jpg")
            center/cover no-repeat;
        color: var(--white);
      }

      .tents-page .services-hero h1,
      .tents-page .services-hero p {
        color: #ffffff;
      }

      .services-hero h1 {
        font-family: "Playfair Display", serif;
        font-size: 4rem;
        color: var(--emerald);
        margin-bottom: 1rem;
      }

      .services-hero p {
        color: rgba(255, 255, 255, 0.8);
        font-size: 1.2rem;
        max-width: 600px;
        margin: 0 auto;
      }

      /* Full Pricing Table Section */
      .pricing-table-section {
        padding: 4rem 5%;
        max-width: 1400px;
        margin: 0 auto;
      }

      .pricing-table-header {
        text-align: center;
        margin-bottom: 3rem;
      }

      .pricing-table-header h2 {
        font-family: "Playfair Display", serif;
        font-size: 2.5rem;
        color: var(--emerald);
        margin-bottom: 1rem;
      }

      .pricing-table-header p {
        color: rgba(255, 255, 255, 0.7);
      }

      .event-pricing-card {
        background: rgba(255, 255, 255, 0.02);
        border: 1px solid rgba(212, 175, 55, 0.15);
        border-radius: 20px;
        margin-bottom: 2rem;
        overflow: hidden;
      }

      .event-header {
        background: linear-gradient(
          135deg,
          rgba(212, 175, 55, 0.1),
          rgba(171, 131, 58, 0.1)
        );
        padding: 1.5rem 2rem;
        display: flex;
        justify-content: space-between;
        align-items: center;
        cursor: pointer;
        transition: all 0.3s;
      }

      .event-header:hover {
        background: linear-gradient(
          135deg,
          rgba(212, 175, 55, 0.2),
          rgba(171, 131, 58, 0.2)
        );
      }

      .event-title {
        font-family: "Playfair Display", serif;
        font-size: 1.5rem;
        color: var(--mint);
        display: flex;
        align-items: center;
        gap: 1rem;
      }

      .event-icon {
        font-size: 2rem;
      }

      .toggle-icon {
        font-size: 1.5rem;
        color: var(--emerald);
        transition: transform 0.3s;
      }

      .event-pricing-card.expanded .toggle-icon {
        transform: rotate(180deg);
      }

      .pricing-details {
        display: none;
        padding: 2rem;
      }

      .event-pricing-card.expanded .pricing-details {
        display: block;
        animation: slideDown 0.3s ease;
      }

      @keyframes slideDown {
        from {
          opacity: 0;
          transform: translateY(-10px);
        }
        to {
          opacity: 1;
          transform: translateY(0);
        }
      }

      .class-section {
        margin-bottom: 2rem;
      }

      .class-section:last-child {
        margin-bottom: 0;
      }

      .class-title {
        font-size: 1.1rem;
        color: var(--emerald);
        margin-bottom: 1rem;
        padding-bottom: 0.5rem;
        border-bottom: 1px solid rgba(212, 175, 55, 0.2);
        text-transform: uppercase;
        letter-spacing: 2px;
      }

      .package-row {
        display: grid;
        grid-template-columns: 1fr 1fr 1fr;
        gap: 1.5rem;
      }

      .package-item {
        background: rgba(0, 0, 0, 0.3);
        border: 1px solid rgba(212, 175, 55, 0.1);
        border-radius: 12px;
        padding: 1.5rem;
        text-align: center;
        transition: all 0.3s;
      }

      .package-item:hover {
        border-color: var(--emerald);
        transform: translateY(-3px);
      }

      .package-name {
        font-family: "Playfair Display", serif;
        font-size: 1.1rem;
        margin-bottom: 0.5rem;
        text-transform: uppercase;
      }

      .package-item.basic .package-name {
        color: var(--emerald-dark);
      }
      .package-item.standard .package-name {
        color: var(--emerald);
      }
      .package-item.premium .package-name {
        color: var(--mint);
      }

      .package-price-display {
        font-size: 1.8rem;
        font-weight: 700;
        color: var(--white);
        margin-bottom: 0.5rem;
      }

      .package-price-display span {
        font-size: 0.8rem;
        color: rgba(255, 255, 255, 0.6);
        display: block;
      }

      .package-estimate {
        padding: 1rem 1.2rem;
        background: rgba(212, 175, 55, 0.08);
        border: 1px solid rgba(212, 175, 55, 0.25);
        border-radius: 12px;
        color: var(--emerald);
        font-size: 1rem;
        font-weight: 700;
      }

      .book-now-btn {
        display: inline-block;
        margin-top: 1rem;
        padding: 0.6rem 1.2rem;
        background: var(--emerald-gradient);
        color: var(--dark);
        text-decoration: none;
        border-radius: 20px;
        font-size: 0.85rem;
        font-weight: 700;
        transition: all 0.3s;
      }

      .book-now-btn:hover {
        background: linear-gradient(
          135deg,
          var(--emerald-light),
          var(--emerald)
        );
        transform: scale(1.05);
      }

      /* Service Cards with Prices */
      .services-grid-with-prices {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 2rem;
        max-width: 1400px;
        margin: 0 auto;
        padding: 0 2rem 4rem;
      }

      .service-price-card {
        background: rgba(255, 255, 255, 0.02);
        border: 1px solid rgba(212, 175, 55, 0.15);
        border-radius: 20px;
        overflow: hidden;
        transition: all 0.4s;
      }

      .service-price-card:hover {
        border-color: var(--emerald);
        transform: translateY(-5px);
        box-shadow: 0 20px 40px rgba(212, 175, 55, 0.15);
      }

      .tents-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
        gap: 1.5rem;
        margin-top: 2rem;
      }

      .tent-card {
        background: rgba(255, 255, 255, 0.05);
        border: 1px solid rgba(212, 175, 55, 0.15);
        border-radius: 20px;
        padding: 1.8rem;
        transition:
          transform 0.3s,
          border-color 0.3s;
      }

      .tent-card:hover {
        transform: translateY(-5px);
        border-color: var(--emerald);
      }

      .tent-card h3 {
        margin-bottom: 1rem;
        color: var(--emerald);
      }

      .tent-card p {
        color: rgba(255, 255, 255, 0.85);
        line-height: 1.8;
      }

      .tent-card .tent-size {
        margin: 1rem 0;
        font-weight: 700;
      }

      .service-price-header {
        background: linear-gradient(
          135deg,
          rgba(212, 175, 55, 0.1),
          rgba(171, 131, 58, 0.1)
        );
        padding: 2rem;
        text-align: center;
      }

      .service-price-icon {
        font-size: 3.5rem;
        margin-bottom: 1rem;
      }

      .service-price-header h3 {
        font-family: "Playfair Display", serif;
        font-size: 1.8rem;
        color: var(--mint);
      }

      .service-price-body {
        padding: 2rem;
      }

      .starting-price {
        text-align: center;
        margin-bottom: 1.5rem;
        padding-bottom: 1.5rem;
        border-bottom: 1px solid rgba(212, 175, 55, 0.1);
      }

      .starting-price-label {
        color: rgba(255, 255, 255, 0.6);
        font-size: 0.9rem;
        text-transform: uppercase;
        letter-spacing: 2px;
        margin-bottom: 0.5rem;
      }

      .starting-price-amount {
        font-family: "Playfair Display", serif;
        font-size: 2.2rem;
        color: var(--emerald);
      }

      .price-range {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 0.75rem;
        margin-bottom: 1.5rem;
        font-size: 0.9rem;
      }

      .price-range-item {
        text-align: center;
        padding: 0.8rem 0.6rem;
        border-radius: 12px;
        background: rgba(255, 255, 255, 0.04);
        border: 1px solid rgba(212, 175, 55, 0.16);
        display: flex;
        flex-direction: column;
        justify-content: center;
        gap: 0.35rem;
        min-height: 84px;
      }

      .price-range-item:nth-child(1) {
        border-color: rgba(43, 175, 118, 0.35);
      }

      .price-range-item:nth-child(2) {
        border-color: rgba(212, 175, 55, 0.35);
      }

      .price-range-item:nth-child(3) {
        border-color: rgba(125, 212, 252, 0.25);
      }

      .price-range-label {
        color: var(--mint);
        font-size: 0.72rem;
        text-transform: uppercase;
        letter-spacing: 1px;
      }

      .price-range-value {
        color: #fff3b0;
        font-weight: 800;
        line-height: 1.4;
        text-shadow: 0 0 10px rgba(255, 243, 176, 0.25);
      }

      .service-cta {
        display: block;
        width: 100%;
        padding: 1rem;
        background: linear-gradient(135deg, var(--emerald), var(--mint));
        color: var(--dark);
        text-align: center;
        text-decoration: none;
        font-weight: 700;
        border-radius: 10px;
        transition: all 0.3s;
      }

      .service-cta:hover {
        transform: scale(1.02);
        box-shadow: 0 10px 30px rgba(212, 175, 55, 0.3);
      }

      /* BOOK PAGE */
      .book-page {
        background:
          linear-gradient(rgba(5, 5, 5, 0.92), rgba(0, 0, 0, 0.96)),
          url("https://images.unsplash.com/photo-1524758631624-e2822e304c36?auto=format&fit=crop&w=1400&q=80")
            center/cover no-repeat;
        min-height: 100vh;
        padding: 2rem 5% 6rem;
      }

      .services-page {
        background:
          linear-gradient(rgba(8, 8, 8, 0.88), rgba(0, 0, 0, 0.95)),
          url("https://images.unsplash.com/photo-1515378791036-0648a3ef77b2?auto=format&fit=crop&w=1400&q=80")
            center/cover no-repeat;
      }

      .event-types-page {
        background:
          linear-gradient(rgba(6, 6, 6, 0.9), rgba(0, 0, 0, 0.95)),
          url("https://images.unsplash.com/photo-1497493292307-31c376b6e479?auto=format&fit=crop&w=1400&q=80")
            center/cover no-repeat;
      }

      .accessories-page {
        background:
          linear-gradient(rgba(7, 7, 7, 0.9), rgba(0, 0, 0, 0.96)),
          url("https://images.unsplash.com/photo-1512436991641-6745cdb1723f?auto=format&fit=crop&w=1400&q=80")
            center/cover no-repeat;
      }

      .questionnaire-page {
        background:
          linear-gradient(rgba(5, 5, 5, 0.9), rgba(0, 0, 0, 0.95)),
          url("https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=1400&q=80")
            center/cover no-repeat;
      }

      .locations-page {
        background:
          linear-gradient(rgba(6, 6, 6, 0.88), rgba(0, 0, 0, 0.95)),
          url("https://images.unsplash.com/photo-1500534314209-a25ddb2bd429?auto=format&fit=crop&w=1400&q=80")
            center/cover no-repeat;
      }

      .myAccount-page {
        background:
          linear-gradient(rgba(5, 5, 5, 0.88), rgba(0, 0, 0, 0.95)),
          url("https://images.unsplash.com/photo-1517142089942-ba376ce32a2e?auto=format&fit=crop&w=1400&q=80")
            center/cover no-repeat;
        min-height: 100vh;
        padding: 6rem 5% 4rem;
      }

      .account-header {
        text-align: center;
        color: #ffffff;
        margin-bottom: 3rem;
      }

      .account-header h1 {
        font-family: "Playfair Display", serif;
        font-size: 3.5rem;
        color: var(--emerald);
        margin-bottom: 1rem;
      }

      .account-header p {
        color: rgba(255, 255, 255, 0.8);
        font-size: 1.1rem;
        max-width: 700px;
        margin: 0 auto;
      }

      .account-form {
        max-width: 700px;
        margin: 0 auto;
        background: rgba(0, 0, 0, 0.65);
        border: 1px solid rgba(255, 255, 255, 0.12);
        border-radius: 25px;
        padding: 2.5rem;
        backdrop-filter: blur(18px);
      }

      .account-form label {
        display: block;
        color: rgba(255, 255, 255, 0.85);
        margin-bottom: 0.5rem;
        font-weight: 600;
      }

      .account-form input {
        width: 100%;
        padding: 0.95rem 1rem;
        margin-bottom: 1.4rem;
        border-radius: 15px;
        border: 1px solid rgba(255, 255, 255, 0.15);
        background: rgba(255, 255, 255, 0.05);
        color: #fff;
        font-size: 1rem;
      }

      .account-form input:focus {
        outline: none;
        border-color: var(--emerald);
        box-shadow: 0 0 20px rgba(212, 175, 55, 0.18);
        background: rgba(255, 255, 255, 0.08);
      }

      .account-form button {
        width: 100%;
        padding: 1rem 1.2rem;
        background: linear-gradient(135deg, var(--emerald), var(--mint));
        border: none;
        color: var(--dark);
        font-weight: 700;
        border-radius: 20px;
        cursor: pointer;
        transition: all 0.3s ease;
      }

      .account-form button:hover {
        transform: translateY(-2px);
        box-shadow: 0 15px 35px rgba(212, 175, 55, 0.25);
      }

      .account-message {
        margin-top: 1rem;
        color: rgba(255, 255, 255, 0.9);
        font-size: 0.95rem;
      }

      .book-header {
        text-align: center;
        padding: 3rem 0;
      }

      .book-header h1 {
        font-family: "Playfair Display", serif;
        font-size: 3.5rem;
        color: var(--emerald);
        margin-bottom: 1rem;
      }

      .book-header p {
        color: rgba(255, 255, 255, 0.7);
        font-size: 1.1rem;
      }

      .booking-container {
        max-width: 1000px;
        margin: 0 auto;
        background: rgba(255, 255, 255, 0.02);
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 30px;
        padding: 3rem;
        backdrop-filter: blur(20px);
      }

      .form-progress {
        display: flex;
        justify-content: space-between;
        margin-bottom: 3rem;
        position: relative;
      }

      .form-progress::before {
        content: "";
        position: absolute;
        top: 20px;
        left: 10%;
        right: 10%;
        height: 2px;
        background: rgba(212, 175, 55, 0.2);
        z-index: 0;
      }

      .progress-step {
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 0.5rem;
        z-index: 1;
      }

      .step-circle {
        width: 40px;
        height: 40px;
        border-radius: 50%;
        background: var(--dark);
        border: 2px solid rgba(212, 175, 55, 0.3);
        display: flex;
        align-items: center;
        justify-content: center;
        font-weight: 700;
        color: var(--emerald);
        transition: all 0.3s;
      }

      .progress-step.active .step-circle {
        background: var(--emerald);
        color: var(--dark);
        border-color: var(--emerald);
        box-shadow: 0 0 20px rgba(212, 175, 55, 0.5);
      }

      .step-label {
        font-size: 0.8rem;
        color: rgba(255, 255, 255, 0.6);
        text-transform: uppercase;
        letter-spacing: 1px;
      }

      .form-grid {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 1.5rem;
      }

      .form-group {
        position: relative;
      }

      .form-group.full-width {
        grid-column: 1 / -1;
      }

      .form-group label {
        display: block;
        margin-bottom: 0.5rem;
        color: var(--mint);
        font-weight: 400;
        letter-spacing: 1px;
        font-size: 0.85rem;
        text-transform: uppercase;
      }

      .form-group input,
      .form-group select,
      .form-group textarea {
        width: 100%;
        padding: 1rem 1.2rem;
        background: rgba(0, 0, 0, 0.3);
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 10px;
        color: var(--white);
        font-family: "Lato", sans-serif;
        transition: all 0.3s;
        font-size: 1rem;
      }

      .form-group input:focus,
      .form-group select:focus,
      .form-group textarea:focus {
        outline: none;
        border-color: var(--emerald);
        box-shadow: 0 0 15px rgba(212, 175, 55, 0.2);
        background: rgba(0, 0, 0, 0.5);
      }

      .service-options {
        display: grid;
        grid-template-columns: repeat(2, minmax(180px, 1fr));
        gap: 0.75rem;
        margin-top: 0.6rem;
      }

      .service-options label {
        display: flex;
        align-items: center;
        gap: 0.6rem;
        padding: 0.9rem 1rem;
        background: rgba(255, 255, 255, 0.05);
        border: 1px solid rgba(212, 175, 55, 0.15);
        border-radius: 12px;
        cursor: pointer;
        color: rgba(255, 255, 255, 0.9);
        font-size: 0.95rem;
      }

      .service-options input[type="checkbox"] {
        width: 18px;
        height: 18px;
        accent-color: #2baf76;
      }

      .service-cost-list {
        display: grid;
        gap: 0.8rem;
        margin-top: 0.75rem;
      }

      .service-cost-item {
        display: flex;
        justify-content: space-between;
        background: rgba(255, 255, 255, 0.05);
        padding: 1rem;
        border: 1px solid rgba(212, 175, 55, 0.15);
        border-radius: 12px;
        color: rgba(255, 255, 255, 0.95);
      }

      .location-grid {
        display: grid;
        grid-template-columns: repeat(4, minmax(180px, 1fr));
        gap: 1.5rem;
        margin-top: 2rem;
      }

      .location-grid h3 {
        color: var(--emerald);
        margin-bottom: 0.75rem;
      }

      .location-grid ul {
        list-style: disc inside;
        color: rgba(255, 255, 255, 0.85);
        line-height: 1.8;
      }

      .color-wheel-section {
        display: flex;
        align-items: center;
        gap: 1rem;
      }

      .color-wheel-section input[type="color"] {
        width: 72px;
        height: 72px;
        border: none;
        border-radius: 50%;
        padding: 0;
        cursor: pointer;
        background: none;
      }

      .color-selection-meta {
        display: flex;
        flex-direction: column;
        gap: 0.25rem;
        color: rgba(255, 255, 255, 0.9);
      }

      .color-selection-meta span:first-child {
        font-size: 0.85rem;
        color: var(--mint);
      }

      .color-selection-meta span:last-child {
        font-size: 1rem;
        font-weight: 700;
        letter-spacing: 0.75px;
      }

      @media (max-width: 768px) {
        .color-wheel-section {
          flex-direction: column;
          align-items: flex-start;
        }
      }

      /* Package Selection */
      .package-section {
        grid-column: 1 / -1;
        margin: 1rem 0;
      }

      .package-tabs {
        display: flex;
        justify-content: center;
        gap: 1rem;
        margin-bottom: 1.5rem;
      }

      .package-tab {
        padding: 0.8rem 1.5rem;
        background: transparent;
        border: 1px solid rgba(212, 175, 55, 0.3);
        color: var(--white);
        border-radius: 25px;
        cursor: pointer;
        font-weight: 600;
        transition: all 0.3s;
      }

      .package-tab.active {
        background: linear-gradient(135deg, var(--emerald), var(--mint));
        color: var(--dark);
        border-color: transparent;
      }

      .package-cards {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 1.5rem;
      }

      .package-card {
        background: rgba(0, 0, 0, 0.3);
        border: 2px solid rgba(212, 175, 55, 0.2);
        border-radius: 15px;
        padding: 2rem;
        text-align: center;
        cursor: pointer;
        transition: all 0.3s;
        position: relative;
      }

      .package-card:hover {
        transform: translateY(-5px);
        border-color: rgba(212, 175, 55, 0.5);
      }

      .package-card.selected {
        border-color: var(--emerald);
        background: rgba(212, 175, 55, 0.1);
      }

      .package-card.selected::before {
        content: "✓";
        position: absolute;
        top: -10px;
        right: -10px;
        width: 30px;
        height: 30px;
        background: var(--emerald);
        color: var(--dark);
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        font-weight: 700;
      }

      .package-tier-name {
        font-family: "Playfair Display", serif;
        font-size: 1.3rem;
        margin-bottom: 0.5rem;
        text-transform: uppercase;
        letter-spacing: 2px;
      }

      .package-card[data-tier="basic"] .package-tier-name {
        color: var(--emerald-dark);
      }
      .package-card[data-tier="standard"] .package-tier-name {
        color: var(--emerald);
      }
      .package-card[data-tier="premium"] .package-tier-name {
        color: var(--mint);
      }

      .package-price {
        font-size: 1.8rem;
        font-weight: 700;
        margin-bottom: 1rem;
      }

      .submit-btn {
        width: 100%;
        padding: 1.3rem;
        margin-top: 2rem;
        background: linear-gradient(135deg, var(--emerald), var(--mint));
        border: none;
        border-radius: 12px;
        color: var(--dark);
        font-weight: 700;
        font-size: 1.1rem;
        letter-spacing: 2px;
        cursor: pointer;
        transition: all 0.3s;
        text-transform: uppercase;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 0.8rem;
      }

      .submit-btn:hover {
        transform: translateY(-3px);
        box-shadow: 0 15px 40px rgba(212, 175, 55, 0.4);
      }

      /* Terms & Conditions Section */
      .terms-section {
        max-width: 1200px;
        margin: 6rem auto;
        padding: 4rem 2rem;
        background: linear-gradient(
          135deg,
          rgba(212, 175, 55, 0.05),
          rgba(171, 131, 58, 0.05)
        );
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 15px;
      }

      .terms-section h2 {
        font-family: "Playfair Display", serif;
        font-size: 2.5rem;
        color: var(--emerald);
        text-align: center;
        margin-bottom: 3rem;
        letter-spacing: 2px;
      }

      .terms-section h3 {
        font-family: "Playfair Display", serif;
        font-size: 1.5rem;
        color: var(--emerald);
        margin-top: 2.5rem;
        margin-bottom: 1rem;
        letter-spacing: 1px;
      }

      .terms-section p,
      .terms-section li {
        color: rgba(255, 255, 255, 0.8);
        line-height: 1.8;
        font-size: 0.95rem;
      }

      .terms-section ul,
      .terms-section ol {
        margin-left: 2rem;
        margin-bottom: 1rem;
      }

      .terms-section li {
        margin-bottom: 0.7rem;
      }

      .terms-actions {
        text-align: center;
        margin-bottom: 2rem;
      }

      .terms-section strong {
        color: var(--emerald);
      }

      /* LIVE CHAT PAGE */
      .livechat-page {
        background:
          linear-gradient(rgba(5, 5, 5, 0.55), rgba(5, 5, 5, 0.55)),
          url("https://i.ibb.co/zT77Jj3r/vitaly-gariev-N1-T17l-Wm-Vss-unsplash.jpg")
            center/cover no-repeat;
        min-height: 100vh;
        padding: 8rem 5% 2rem;
        display: flex;
        flex-direction: column;
      }

      .livechat-header {
        text-align: center;
        margin-bottom: 2rem;
      }

      .livechat-header h1 {
        font-family: "Playfair Display", serif;
        font-size: 3rem;
        color: #fff;
        margin-bottom: 0.5rem;
        text-shadow: 0 0 20px rgba(0, 0, 0, 0.5);
      }

      .livechat-container {
        max-width: 1200px;
        margin: 0 auto;
        display: grid;
        grid-template-columns: 280px 1fr;
        gap: 1.5rem;
        min-height: 600px;
        background: rgba(0, 0, 0, 0.72);
        border: 1px solid rgba(255, 255, 255, 0.16);
        border-radius: 20px;
        overflow: hidden;
        backdrop-filter: blur(28px);
        box-shadow: 0 30px 80px rgba(0, 0, 0, 0.45);
      }

      .chat-sidebar {
        background: rgba(0, 0, 0, 0.3);
        border-right: 1px solid rgba(212, 175, 55, 0.1);
        padding: 1.5rem 0;
        overflow-y: auto;
      }

      .agent-item {
        padding: 1rem 1.5rem;
        cursor: pointer;
        border-left: 3px solid transparent;
        transition: all 0.3s;
        display: flex;
        align-items: center;
        gap: 0.8rem;
      }

      .agent-item:hover {
        background: rgba(212, 175, 55, 0.08);
        border-left-color: var(--emerald);
      }

      .agent-item.active {
        background: rgba(212, 175, 55, 0.12);
        border-left-color: var(--emerald);
        color: var(--emerald);
      }

      .agent-avatar {
        width: 40px;
        height: 40px;
        border-radius: 50%;
        background: linear-gradient(135deg, var(--emerald), var(--mint));
        display: flex;
        align-items: center;
        justify-content: center;
        font-weight: 700;
        color: var(--dark);
        font-size: 0.9rem;
      }

      .agent-info {
        flex: 1;
        min-width: 0;
      }

      .agent-name {
        font-size: 0.9rem;
        font-weight: 600;
        color: rgba(255, 255, 255, 0.9);
        white-space: nowrap;
        overflow: hidden;
        text-overflow: ellipsis;
      }

      .agent-status {
        font-size: 0.75rem;
        color: #4ade80;
        text-transform: uppercase;
        letter-spacing: 0.5px;
      }

      .chat-main {
        display: flex;
        flex-direction: column;
        overflow: hidden;
      }

      .chat-header {
        padding: 1.5rem;
        border-bottom: 1px solid rgba(212, 175, 55, 0.1);
        background: rgba(0, 0, 0, 0.2);
      }

      .chat-header h3 {
        font-size: 1.2rem;
        color: var(--emerald);
        margin: 0;
      }

      .chat-messages {
        flex: 1;
        overflow-y: auto;
        padding: 1.5rem;
        display: flex;
        flex-direction: column;
        gap: 1rem;
      }

      .chat-message {
        display: flex;
        gap: 0.8rem;
        animation: slideIn 0.3s ease;
      }

      @keyframes slideIn {
        from {
          opacity: 0;
          transform: translateY(10px);
        }
        to {
          opacity: 1;
          transform: translateY(0);
        }
      }

      .chat-message.user {
        justify-content: flex-end;
      }

      .message-avatar {
        width: 32px;
        height: 32px;
        border-radius: 50%;
        background: linear-gradient(135deg, var(--emerald), var(--mint));
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 0.75rem;
        font-weight: 700;
        color: var(--dark);
        flex-shrink: 0;
      }

      .chat-message.user .message-avatar {
        order: 2;
        background: linear-gradient(135deg, #4ade80, #22c55e);
      }

      .message-content {
        max-width: 65%;
        display: flex;
        flex-direction: column;
        gap: 0.25rem;
      }

      .message-text {
        padding: 0.75rem 1rem;
        border-radius: 12px;
        background: rgba(212, 175, 55, 0.08);
        border: 1px solid rgba(212, 175, 55, 0.2);
        color: rgba(255, 255, 255, 0.9);
        font-size: 0.95rem;
        line-height: 1.4;
        word-wrap: break-word;
      }

      .chat-message.user .message-text {
        background: rgba(212, 175, 55, 0.2);
        border-color: rgba(212, 175, 55, 0.4);
        color: var(--white);
      }

      .message-time {
        font-size: 0.75rem;
        color: rgba(255, 255, 255, 0.4);
        padding: 0 1rem;
      }

      .chat-input-area {
        padding: 1.5rem;
        border-top: 1px solid rgba(212, 175, 55, 0.1);
        background: rgba(0, 0, 0, 0.2);
        display: flex;
        gap: 0.8rem;
      }

      .chat-input-area input {
        flex: 1;
        padding: 0.8rem 1rem;
        background: rgba(255, 255, 255, 0.05);
        border: 1px solid rgba(212, 175, 55, 0.2);
        border-radius: 20px;
        color: var(--white);
        font-family: "Lato", sans-serif;
        transition: all 0.3s;
      }

      .chat-input-area input:focus {
        outline: none;
        border-color: var(--emerald);
        box-shadow: 0 0 15px rgba(212, 175, 55, 0.15);
        background: rgba(255, 255, 255, 0.08);
      }

      .chat-send-btn {
        padding: 0.8rem 1.5rem;
        background: linear-gradient(135deg, var(--emerald), var(--mint));
        border: none;
        border-radius: 20px;
        color: var(--dark);
        font-weight: 700;
        cursor: pointer;
        transition: all 0.3s;
        font-size: 0.9rem;
        white-space: nowrap;
      }

      .chat-send-btn:hover {
        transform: translateY(-2px);
        box-shadow: 0 10px 25px rgba(212, 175, 55, 0.3);
      }

      .chat-send-btn:active {
        transform: translateY(0);
      }

      @media (max-width: 768px) {
        .livechat-container {
          grid-template-columns: 1fr;
          grid-template-rows: auto 1fr;
          height: auto;
          min-height: 600px;
        }

        .chat-sidebar {
          display: block;
          border-right: none;
          border-bottom: 1px solid rgba(212, 175, 55, 0.1);
          padding: 1rem 0;
          max-height: 220px;
          overflow-y: auto;
        }

        .agent-item {
          padding: 0.9rem 1.2rem;
        }

        .chat-messages {
          max-height: 320px;
        }

        .message-content {
          max-width: 90%;
        }
      }

      /* Footer */
      footer {
        background: var(--darker);
        padding: 3rem 5%;
        text-align: center;
        border-top: 1px solid rgba(212, 175, 55, 0.2);
      }

      .footer-logo {
        width: 80px;
        margin-bottom: 1rem;
      }

      .footer-slogan {
        color: var(--red);
        font-family: "Playfair Display", serif;
        letter-spacing: 4px;
        margin-bottom: 1.5rem;
      }

      .footer-contact {
        display: flex;
        justify-content: center;
        gap: 3rem;
        margin-bottom: 2rem;
        flex-wrap: wrap;
      }

      .footer-contact span {
        color: rgba(255, 255, 255, 0.7);
        display: flex;
        align-items: center;
        gap: 0.5rem;
      }

      /* WhatsApp Float */
      .whatsapp-float {
        position: fixed;
        bottom: 30px;
        right: 30px;
        z-index: 999;
        animation: pulseWhatsApp 2s infinite;
      }

      @keyframes pulseWhatsApp {
        0%,
        100% {
          box-shadow: 0 0 0 0 rgba(37, 211, 102, 0.7);
        }
        50% {
          box-shadow: 0 0 0 20px rgba(37, 211, 102, 0);
        }
      }

      .whatsapp-btn {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        background: #25d366;
        color: white;
        padding: 1rem 1.5rem;
        border-radius: 50px;
        text-decoration: none;
        font-weight: 700;
        box-shadow: 0 10px 30px rgba(37, 211, 102, 0.4);
        transition: all 0.3s;
      }

      .whatsapp-btn:hover {
        transform: scale(1.05);
      }

      /* MOBILE RESPONSIVE */
      @media (max-width: 768px) {
        .nav-links {
          display: none;
          position: absolute;
          top: 100%;
          left: 0;
          right: 0;
          background: rgba(5, 5, 5, 0.98);
          flex-direction: column;
          padding: 2rem 1.5rem;
          gap: 1.5rem;
          border-bottom: 1px solid rgba(212, 175, 55, 0.2);
          max-height: calc(100vh - 80px);
          overflow-y: auto;
        }

        .nav-links a {
          padding: 0.75rem 0;
        }

        .nav-links.active {
          display: flex;
        }

        .mobile-menu-btn {
          display: flex;
        }

        .hero-logo-large {
          width: 180px;
        }

        .hero-title {
          font-size: 2.5rem;
        }

        .hero-slogan {
          font-size: 1.2rem;
          letter-spacing: 3px;
        }

        .pricing-card,
        .package-card,
        .booking-container,
        .about-text-side,
        .about-image-side,
        .service-options label {
          padding: 1.5rem;
        }

        .hero-cta {
          width: 100%;
          justify-content: center;
          padding: 1rem 1.5rem;
        }

        .pricing-cards {
          grid-template-columns: 1fr;
        }

        .pricing-card.featured {
          transform: none;
        }

        .about-content-split {
          grid-template-columns: 1fr;
        }

        .about-image-side {
          min-height: 300px;
          order: -1;
        }

        .about-text-side {
          padding: 2rem;
        }

        .stats-row {
          grid-template-columns: 1fr;
          gap: 1.5rem;
        }

        .services-grid-with-prices {
          grid-template-columns: 1fr;
        }

        .service-options {
          grid-template-columns: 1fr;
        }

        .package-row {
          grid-template-columns: 1fr;
        }

        .booking-container {
          padding: 1.5rem;
          border-radius: 20px;
        }

        .form-grid {
          grid-template-columns: 1fr;
        }

        .package-cards {
          grid-template-columns: 1fr;
        }

        .location-grid {
          grid-template-columns: 1fr;
        }

        .package-tabs {
          flex-direction: column;
          align-items: center;
        }

        .section-header h2,
        .about-hero-content h1,
        .services-hero h1,
        .book-header h1 {
          font-size: 2.2rem;
        }

        .footer-contact {
          flex-direction: column;
          gap: 1rem;
        }

        .whatsapp-float {
          bottom: 20px;
          right: 20px;
        }

        .whatsapp-btn span {
          display: none;
        }

        .nav-links li {
          width: 100%;
          text-align: center;
        }

        .nav-links a {
          display: block;
          width: 100%;
          font-size: 0.95rem;
          padding: 0.85rem 0;
        }

        .page {
          padding-top: 100px;
        }

        .account-form,
        .booking-container,
        .package-card,
        .pricing-card,
        .chat-main,
        .chat-sidebar,
        .section-header,
        .about-text-side,
        .about-image-side {
          width: 100%;
          max-width: 100%;
        }

        .farmail,
        .form-grid,
        .package-cards,
        .location-grid {
          width: 100%;
        }

        .chat-messages {
          max-height: 420px;
        }

        .livechat-container {
          min-height: auto;
        }

        img,
        iframe,
        video,
        embed,
        object {
          max-width: 100%;
          height: auto;
        }
      }

      /* Desktop Enhancements */
      @media (min-width: 1200px) {
        .services-grid-with-prices {
          grid-template-columns: repeat(2, 1fr);
        }
      }
      @keyframes fadeInUp {
        from {
          opacity: 0;
          transform: translateY(20px);
        }
        to {
          opacity: 1;
          transform: translateY(0);
        }
      }
    </style>
  </head>
  <body>
    <!-- Live Wallpaper Canvas -->
    <canvas id="liveWallpaper"></canvas>

    <!-- Navigation -->
    <nav>
      <div class="logo-container">
        <img
          class="logo-img"
          src="https://i.ibb.co/KRWfQQN/moes.jpg"
          alt="Bridal Concepts Uganda logo"
        />
        <span class="logo-text">Bridal Concepts Uganda</span>
      </div>
      <ul class="nav-links" id="navLinks">
        <li>
          <span class="nav-decoration">❋</span
          ><a href="#" class="active" onclick="showPage('home', event)">Home</a
          ><span class="nav-decoration">❋</span>
        </li>
        <li>
          <span class="nav-decoration">✦</span
          ><a href="#" onclick="showPage('about', event)">About</a
          ><span class="nav-decoration">✦</span>
        </li>
        <li>
          <span class="nav-decoration">❋</span
          ><a href="#" onclick="showPage('team', event)">Team</a
          ><span class="nav-decoration">❋</span>
        </li>
        <li>
          <span class="nav-decoration">❋</span
          ><a href="#" onclick="showPage('services', event)">Services</a
          ><span class="nav-decoration">❋</span>
        </li>
        <li>
          <span class="nav-decoration">✦</span
          ><a href="#" onclick="showPage('rentals', event)">Rental Items</a
          ><span class="nav-decoration">✦</span>
        </li>
        <li>
          <span class="nav-decoration">✦</span
          ><a href="#" onclick="showPage('eventTypes', event)">Event Types</a
          ><span class="nav-decoration">✦</span>
        </li>
        <li>
          <span class="nav-decoration">❋</span
          ><a href="#" onclick="showPage('gallery', event)">Gallery</a
          ><span class="nav-decoration">❋</span>
        </li>
        <li>
          <span class="nav-decoration">❋</span
          ><a href="#" onclick="showPage('accessories', event)">Accessories</a
          ><span class="nav-decoration">❋</span>
        </li>
        <li>
          <span class="nav-decoration">✦</span
          ><a href="#" onclick="showPage('myAccount', event)">My Account</a
          ><span class="nav-decoration">✦</span>
        </li>
        <li>
          <span class="nav-decoration">✦</span
          ><a href="#" onclick="showPage('tents', event)">Tents</a
          ><span class="nav-decoration">✦</span>
        </li>
        <li>
          <span class="nav-decoration">❋</span
          ><a href="#" onclick="showPage('locations', event)">Locations</a
          ><span class="nav-decoration">❋</span>
        </li>
        <li>
          <span class="nav-decoration">❋</span
          ><a href="#" onclick="showPage('questionnaire', event)"
            >Questionnaire</a
          ><span class="nav-decoration">❋</span>
        </li>
        <li>
          <span class="nav-decoration">✦</span
          ><a href="#" onclick="showPage('book', event)">Book Now</a
          ><span class="nav-decoration">✦</span>
        </li>
        <li>
          <span class="nav-decoration">❋</span
          ><a href="#" onclick="showPage('livechat', event)">Live Chat</a
          ><span class="nav-decoration">❋</span>
        </li>
        <li>
          <span class="nav-decoration">✦</span
          ><a href="#" onclick="showPage('messagesInbox', event)"
            >Messages Inbox</a
          ><span class="nav-decoration">✦</span>
        </li>
        <li>
          <span class="nav-decoration">❋</span
          ><a
            href="#"
            id="adminNavLink"
            class="admin-nav-link"
            onclick="openAdminLogin(event)"
            >Admin</a
          ><span class="nav-decoration">❋</span>
        </li>
      </ul>
      <div class="mobile-menu-btn" onclick="toggleMobileMenu()">
        <span></span>
        <span></span>
        <span></span>
      </div>
    </nav>

    <div class="admin-login-overlay" id="adminLoginOverlay">
      <div class="admin-login-card">
        <h2>Admin Access</h2>
        <p>Sign in to manage your website and customer conversations.</p>
        <form id="adminLoginForm" onsubmit="handleAdminLogin(event)">
          <label for="adminUsername">Username or email</label>
          <input
            id="adminUsername"
            type="text"
            placeholder="admin@bridalconcepts.com"
            autocomplete="username"
          />
          <label for="adminPassword">Password</label>
          <input
            id="adminPassword"
            type="password"
            placeholder="Enter password"
            autocomplete="current-password"
          />
          <div class="admin-login-error" id="adminLoginError"></div>
          <div class="admin-actions">
            <button type="submit">Login</button>
            <button
              type="button"
              class="admin-cancel-btn"
              onclick="closeAdminLogin()"
            >
              Cancel
            </button>
          </div>
        </form>
      </div>
    </div>

    <div class="page admin-page" id="admin">
      <div class="admin-dashboard">
        <div class="messages-inbox-header">
          <h1>Admin Dashboard</h1>
          <p>
            Use this panel to oversee bookings, inbox messages, and website
            control.
          </p>
        </div>
        <div class="admin-card">
          <h3>Quick controls</h3>
          <p>Jump to the sections you manage most often.</p>
          <div class="admin-actions">
            <button type="button" onclick="showPage('messagesInbox', event)">
              Open Messages Inbox
            </button>
            <button type="button" onclick="showPage('book', event)">
              Open Booking Page
            </button>
            <button type="button" onclick="logoutAdmin(event)">Logout</button>
          </div>
        </div>
      </div>
    </div>

    <!-- HOME PAGE -->
    <div class="page home-page active" id="home">
      <section class="hero-cinematic">
        <div class="hero-slider" id="heroSlider">
          <div
            class="hero-slide active"
            style="
              background-image: url(&quot;https://i.ibb.co/Dftt4gd5/3712bcd4b8dd98c78b1fd5446b06a00f.jpg&quot;);
            "
          >
            <div class="slide-overlay"></div>
          </div>
          <div
            class="hero-slide"
            style="
              background-image: url(&quot;https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=1400&q=80&quot;);
            "
          >
            <div class="slide-overlay"></div>
          </div>
          <div
            class="hero-slide"
            style="
              background-image: url(&quot;https://images.unsplash.com/photo-1504384308090-c894fdcc538d?auto=format&fit=crop&w=1400&q=80&quot;);
            "
          >
            <div class="slide-overlay"></div>
          </div>
        </div>

        <div class="hero-content" id="heroSlideContent">
          <div class="hero-decoration-top">✦ ❋ ✦</div>
          <h1 class="hero-title">Bridal Concepts Uganda</h1>
          <p class="hero-slogan">Luxury . style . perfection</p>
          <div class="hero-decoration-middle">❋ ✦ ❋</div>
          <p class="hero-tagline">
            Transforming your special moments into extraordinary memories with
            bespoke event decoration and styling
          </p>
          <div class="hero-decoration-bottom">✦ ❋ ✦</div>
          <a href="#" class="hero-cta" onclick="showPage('book', event)"
            >Book Your Event →</a
          >
        </div>

        <div class="hero-slide-nav" id="heroSlideNav"></div>
        <div class="scroll-indicator">
          <svg viewBox="0 0 24 24">
            <path d="M7.41 8.59L12 13.17l4.59-4.58L18 10l-6 6-6-6 1.41-1.41z" />
          </svg>
        </div>
      </section>

      <section class="rental-preview-section">
        <div class="rental-preview-card">
          <h2>Rental Items Available</h2>
          <p>Browse our rental options directly from the main page.</p>
          <ul>
            <li>Tents: Ordinary Tent • 50 Seater • UGX 50,000</li>
            <li>Tents: Ordinary Tent • 100 Seater • UGX 100,000</li>
            <li>Napkins: UGX 500, UGX 1,000, UGX 2,000</li>
            <li>Chairs, tables, and backdrop lighting options available too</li>
          </ul>
          <button onclick="showPage('rentals', event)">
            View Rental Items
          </button>
        </div>
      </section>

      <!-- Pricing Preview on Home -->
      <section class="pricing-preview">
        <div class="section-decoration">❋ ✦ ❋</div>
        <div class="section-header">
          <h2>Transparent Pricing</h2>
          <p>Clear, upfront pricing for every budget. No hidden fees.</p>
        </div>
        <div class="section-decoration">✦ ❋ ✦</div>
        <div class="pricing-cards">
          <div class="pricing-card">
            <div class="pricing-tier">Basic Class</div>
            <div class="pricing-amount">
              UGX 300K
              <span>Starting from</span>
            </div>
            <div class="pricing-desc">
              Perfect for intimate gatherings and simple celebrations
            </div>
            <a
              href="#"
              class="view-details-btn"
              onclick="showPage('services', event)"
              >View Details</a
            >
          </div>
          <div class="pricing-card featured">
            <div class="pricing-tier">Middle Class</div>
            <div class="pricing-amount">
              UGX 2M
              <span>Starting from</span>
            </div>
            <div class="pricing-desc">
              Enhanced decor with premium touches for special occasions
            </div>
            <a
              href="#"
              class="view-details-btn"
              onclick="showPage('services', event)"
              >View Details</a
            >
          </div>
          <div class="pricing-card">
            <div class="pricing-tier">First Class</div>
            <div class="pricing-amount">
              UGX 4M
              <span>Starting from</span>
            </div>
            <div class="pricing-desc">
              Luxury experience with exquisite details and full service
            </div>
            <a
              href="#"
              class="view-details-btn"
              onclick="showPage('services', event)"
              >View Details</a
            >
          </div>
        </div>
      </section>
    </div>

    <!-- ABOUT PAGE -->
    <div class="page about-page" id="about">
      <section class="about-hero">
        <div class="about-hero-content">
          <div class="section-decoration">❋ ✦ ❋</div>
          <h1>Our Story</h1>
          <p>
            Crafting moments of magic through the art of luxury event design
          </p>
          <div class="section-decoration">✦ ❋ ✦</div>
        </div>
      </section>

      <div class="about-content-split">
        <div class="about-image-side">
          <img
            class="about-story-image"
            src="https://i.ibb.co/Y716FVnc/IMG-20260605-WA0031.jpg"
            alt="Bridal Concepts Uganda story image"
          />
          <a
            href="https://ibb.co/609SXxrt"
            target="_blank"
            rel="noopener noreferrer"
          >
            <img
              class="about-story-image"
              src="https://i.ibb.co/SwYgf85m/download-17.jpg"
              alt="Bridal Concepts Uganda story additional image"
            />
          </a>
        </div>
        <div class="about-text-side">
          <div class="text-decoration">✦</div>
          <h2>Elevated Event Styling</h2>
          <p>
            Bridal Concepts Uganda transforms every celebration into a luxurious
            experience. Our expert team blends refined design, seamless
            execution, and personalized service to bring your vision to life.
          </p>
          <div class="text-divider">❋ ❋ ❋</div>
          <p>
            From intimate introductions to grand weddings, we craft elegant
            environments where every detail feels intentional, inspired, and
            unforgettable.
          </p>
          <div class="text-decoration">✦</div>
          <h3>Our Philosophy</h3>
          <p>
            Every celebration is a one-of-a-kind story. We begin by listening to
            your vision, then design with precision, passion, and a flawless eye
            for luxury.
          </p>
          <h3>Personalized Luxury</h3>
          <p>
            Your event is custom-tailored from concept to completion. We blend
            premium styling, bespoke florals, and dramatic lighting to create a
            refined atmosphere that feels both personal and extraordinary.
          </p>
          <h3>Why Choose Us</h3>
          <p>
            With Bridal Concepts Uganda, you gain a trusted partner for seamless
            planning, polished installations, and unforgettable experiences. We
            deliver polished event décor that makes your celebration shine.
          </p>
          <p>
            More than décor, we create moments that linger in memories long
            after the celebration ends. With Bridal Concepts Uganda, your event
            becomes a statement of style and a celebration of your story.
          </p>

          <div class="stats-row">
            <div class="stat-item">
              <span class="stat-number">500+</span>
              <span class="stat-label">Events Decorated</span>
            </div>
            <div class="stat-item">
              <span class="stat-number">10+</span>
              <span class="stat-label">Years Experience</span>
            </div>
            <div class="stat-item">
              <span class="stat-number">100%</span>
              <span class="stat-label">Client Satisfaction</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- TEAM PAGE -->
    <div class="page team-page" id="team">
      <section class="team-hero">
        <div class="team-hero-content">
          <div class="section-decoration">❋ ✦ ❋</div>
          <h1>Meet Our Team</h1>
          <p>The creative minds behind your unforgettable events</p>
          <div class="section-decoration">✦ ❋ ✦</div>
        </div>
      </section>

      <div class="team-content">
        <div class="team-intro">
          <div class="text-decoration">✦</div>
          <h2>Passionate Professionals</h2>
          <p>
            Our diverse team of event specialists brings together years of
            experience in luxury event design, floral artistry, lighting design,
            and project management. Each member is dedicated to creating
            extraordinary experiences that exceed expectations.
          </p>
          <div class="text-divider">❋ ❋ ❋</div>
          <p>
            From concept to execution, our team works collaboratively to
            transform your vision into reality. We pride ourselves on attention
            to detail, creative innovation, and flawless execution that makes
            every event truly memorable.
          </p>
          <div class="text-decoration">✦</div>
        </div>

        <div class="team-grid">
          <!-- Managing Director -->
          <div class="team-member">
            <div class="member-photo portrait">
              <img
                src="https://i.ibb.co/Y70WF00d/20260626-085613.jpg"
                alt="KABUGO MOSES"
                style="
                  width: 100%;
                  height: 100%;
                  object-fit: cover;
                  border-radius: 12px;
                "
              />
              <div class="member-overlay">
                <div class="member-social">
                  <a href="tel:0747378298" class="social-link" title="Call"
                    >📞</a
                  >
                </div>
              </div>
            </div>
            <div class="member-info">
              <h3>KABUGO MOSES</h3>
              <span class="member-role">Managing Director</span>
              <p class="member-bio">
                Leading our team with vision and expertise, ensuring every event
                reflects our commitment to excellence.
              </p>
              <div class="member-contact">
                <span>📞 0747378298</span>
              </div>
            </div>
          </div>

          <!-- Secretary -->
          <div class="team-member">
            <div class="member-photo">
              <img
                src="https://i.ibb.co/zqw2y9T/IMG-20260607-WA0010.jpg"
                alt="NEKESA LYDIA"
                style="
                  width: 100%;
                  height: 100%;
                  object-fit: cover;
                  border-radius: 12px;
                "
              />
              <div class="member-overlay">
                <div class="member-social">
                  <a href="tel:0743337561" class="social-link" title="Call"
                    >📞</a
                  >
                </div>
              </div>
            </div>
            <div class="member-info">
              <h3>NEKESA LYDIA</h3>
              <span class="member-role">Secretary</span>
              <p class="member-bio">
                Coordinating seamlessly with clients and our team to ensure
                every detail is perfect from start to finish.
              </p>
              <div class="member-contact">
                <span>📞 0743337561</span>
              </div>
            </div>
          </div>
        </div>

        <div class="team-cta">
          <div class="text-decoration">✦</div>
          <h2>Ready to Create Your Dream Event?</h2>
          <p>
            Contact us today to discuss your event vision. Our professional team
            is ready to bring your dreams to life with unparalleled creativity
            and professionalism.
          </p>
          <a href="#" onclick="showPage('book', event)" class="cta-button">
            Start Your Project
          </a>
          <div class="text-decoration">✦</div>
        </div>
      </div>
    </div>

    <!-- GALLERY PAGE -->
    <div class="page gallery-page" id="gallery">
      <section class="gallery-header">
        <div class="section-decoration">✦ ❋ ✦</div>
        <h1>Our Gallery</h1>
        <p>
          Browse our favorite event setups and décor installations. Every image
          highlights the luxury styling and thoughtful details delivered by
          Bridal Concepts Uganda.
        </p>
        <div class="section-decoration">❋ ✦ ❋</div>
      </section>

      <div class="gallery-grid">
        <div class="gallery-card">
          <img
            src="https://i.ibb.co/CpgJn7Dp/LOVE-LAUGHTER-FOREVER-AFTER-Wefoundus2025-Bride-africanwhite-Groom-lotaboyy-Event-manager.jpg"
            alt="LOVE LAUGHTER FOREVER AFTER"
          />
          <div class="gallery-caption">Love, laughter, forever after</div>
        </div>
        <div class="gallery-card">
          <img
            src="https://i.ibb.co/vvCWGBQf/9a84c8f4a0d798b557d7f0ec49a9a285.jpg"
            alt="9a84c8f4a0d798b557d7f0ec49a9a285"
          />
          <div class="gallery-caption">Captured moment</div>
        </div>
        <div class="gallery-card">
          <img
            src="https://i.ibb.co/h1FYBX9s/80c5d1e7bc1f508b9ccd0a8fd58e4333.jpg"
            alt="80c5d1e7bc1f508b9ccd0a8fd58e4333"
          />
          <div class="gallery-caption">Beautiful event detail</div>
        </div>
        <div class="gallery-card">
          <img
            src="https://i.ibb.co/cSMqNcNP/20260620-202016.jpg"
            alt="20260620-202016"
          />
          <div class="gallery-caption">Story moment</div>
        </div>
        <div class="gallery-card">
          <img
            src="https://i.ibb.co/VYTJrcy0/IMG-20250118-193510-621.jpg"
            alt="IMG-20250118-193510-621"
          />
          <div class="gallery-caption">Timeless memory</div>
        </div>
        <div class="gallery-card">
          <img
            src="https://i.ibb.co/N2cK3rHq/c3118a7ba80c42d6aad0c51b92072a3d.jpg"
            alt="c3118a7ba80c42d6aad0c51b92072a3d"
          />
          <div class="gallery-caption">Elegant celebration</div>
        </div>
        <div class="gallery-card">
          <img
            src="https://i.ibb.co/8LHbr8dX/5bba58c35b7fdc7f54e83e1a99855c5c.jpg"
            alt="5bba58c35b7fdc7f54e83e1a99855c5c"
          />
          <div class="gallery-caption">Radiant moment</div>
        </div>
        <div class="gallery-card">
          <img
            src="https://i.ibb.co/G4DfgYTT/2eb1681a60e4647b7a1a3418cca601e5.jpg"
            alt="2eb1681a60e4647b7a1a3418cca601e5"
          />
          <div class="gallery-caption">Memorable highlight</div>
        </div>
        <div class="gallery-card">
          <img
            src="https://i.ibb.co/wZ29KSrS/bb8ca06f58a8c225c709379d8af024eb.jpg"
            alt="bb8ca06f58a8c225c709379d8af024eb"
          />
          <div class="gallery-caption">Dazzling moment</div>
        </div>
        <div class="gallery-card">
          <img
            src="https://i.ibb.co/C3W4p38L/dc0dfd459d8df7b5398912c2cecb1f71.jpg"
            alt="dc0dfd459d8df7b5398912c2cecb1f71"
          />
          <div class="gallery-caption">Vibrant celebration</div>
        </div>
        <div class="gallery-card">
          <a
            href="https://jumpshare.com/s/BdpCqgrhq9rFoYvUGAmX"
            target="_blank"
            rel="noopener noreferrer"
          >
            <img
              src="https://previews.jumpshare.com/thumb/8347537cc507cff07a90f5a5803f8e5ec6f54d440bd1a408a2fda7484adcfdedcd7a14261382d85eba7b515b42f2caaa08fb9cb99f66b4142844dabe20f4a850c3fc18d9dc531238d839366376f55ae3"
              alt="Jumpshare gallery preview"
            />
          </a>
          <div class="gallery-caption">Shared media preview</div>
        </div>
      </div>
    </div>

    <!-- SERVICES PAGE with VISIBLE PRICES -->
    <div class="page services-page" id="services">
      <section class="services-hero">
        <div class="section-decoration">❋ ✦ ❋</div>
        <h1>Our Services & Prices</h1>
        <p>
          Transparent pricing for every celebration. Choose your package with
          confidence.
        </p>
        <div class="section-decoration">✦ ❋ ✦</div>
      </section>

      <!-- Service Cards with Visible Prices -->
      <div class="services-grid-with-prices">
        <!-- Wedding -->
        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">💒</div>
            <h3>Wedding Decoration</h3>
          </div>
          <div class="service-price-body">
            <div class="starting-price">
              <div class="starting-price-label">Guest range</div>
              <div class="starting-price-amount">50 - 2000 guests</div>
            </div>
            <div class="price-range">
              <div class="price-range-item">
                <div class="price-range-label">Basic</div>
                <div class="price-range-value">UGX 3M - 15M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">Middle</div>
                <div class="price-range-value">UGX 10M - 35M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">First</div>
                <div class="price-range-value">UGX 35M - 100M</div>
              </div>
            </div>
            <a href="#" class="service-cta" onclick="selectService('wedding')"
              >Book Wedding Package</a
            >
          </div>
        </div>

        <!-- Introduction -->
        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">🎊</div>
            <h3>Introduction (Kwanjula)</h3>
          </div>
          <div class="service-price-body">
            <div class="starting-price">
              <div class="starting-price-label">Guest range</div>
              <div class="starting-price-amount">50 - 1000 guests</div>
            </div>
            <div class="price-range">
              <div class="price-range-item">
                <div class="price-range-label">Basic</div>
                <div class="price-range-value">UGX 1.5M - 10M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">Middle</div>
                <div class="price-range-value">UGX 5M - 25M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">First</div>
                <div class="price-range-value">UGX 15M - 60M</div>
              </div>
            </div>
            <p class="service-greeting">
              Warm congratulations on your introduction ceremony — let us make
              your Kwanjula elegant and memorable.
            </p>
            <a
              href="#"
              class="service-cta"
              onclick="selectService('introduction')"
              >Book Introduction</a
            >
          </div>
        </div>

        <!-- Kukyala -->
        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">💍</div>
            <h3>Kukyala Decor</h3>
          </div>
          <div class="service-price-body">
            <div class="starting-price">
              <div class="starting-price-label">Guest range</div>
              <div class="starting-price-amount">15 - 100 guests</div>
            </div>
            <div class="price-range">
              <div class="price-range-item">
                <div class="price-range-label">Basic</div>
                <div class="price-range-value">UGX 1M - 8M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">Middle</div>
                <div class="price-range-value">UGX 8M - 20M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">First</div>
                <div class="price-range-value">UGX 20M - 40M</div>
              </div>
            </div>
            <a href="#" class="service-cta" onclick="selectService('kukyala')"
              >Book Kukyala</a
            >
          </div>
        </div>

        <!-- Birthday -->
        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">🎂</div>
            <h3>Birthday Parties</h3>
          </div>
          <div class="service-price-body">
            <div class="starting-price">
              <div class="starting-price-label">Guest range</div>
              <div class="starting-price-amount">20 - 300 guests</div>
            </div>
            <div class="price-range">
              <div class="price-range-item">
                <div class="price-range-label">Basic</div>
                <div class="price-range-value">UGX 500K - 3M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">Middle</div>
                <div class="price-range-value">UGX 3M - 8M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">First</div>
                <div class="price-range-value">UGX 8M - 15M</div>
              </div>
            </div>
            <a href="#" class="service-cta" onclick="selectService('birthday')"
              >Book Birthday</a
            >
          </div>
        </div>

        <!-- Bridal Shower -->
        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">👰</div>
            <h3>Bridal Shower</h3>
          </div>
          <div class="service-price-body">
            <div class="starting-price">
              <div class="starting-price-label">Guest range</div>
              <div class="starting-price-amount">20 - 200 guests</div>
            </div>
            <div class="price-range">
              <div class="price-range-item">
                <div class="price-range-label">Basic</div>
                <div class="price-range-value">UGX 300K - 1.5M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">Middle</div>
                <div class="price-range-value">UGX 1.5M - 5M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">First</div>
                <div class="price-range-value">UGX 5M - 10M</div>
              </div>
            </div>
            <a
              href="#"
              class="service-cta"
              onclick="selectService('bridal-shower')"
              >Book Bridal Shower</a
            >
          </div>
        </div>

        <!-- Baby Shower -->
        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">🍼</div>
            <h3>Baby Shower</h3>
          </div>
          <div class="service-price-body">
            <div class="starting-price">
              <div class="starting-price-label">Guest range</div>
              <div class="starting-price-amount">20 - 120 guests</div>
            </div>
            <div class="price-range">
              <div class="price-range-item">
                <div class="price-range-label">Basic</div>
                <div class="price-range-value">UGX 400K - 1.2M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">Middle</div>
                <div class="price-range-value">UGX 1.2M - 3M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">First</div>
                <div class="price-range-value">UGX 3M - 6M</div>
              </div>
            </div>
            <a
              href="#"
              class="service-cta"
              onclick="selectService('baby-shower')"
              >Book Baby Shower</a
            >
          </div>
        </div>

        <!-- Kuhingira -->
        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">🏡</div>
            <h3>Kuhingira</h3>
          </div>
          <div class="service-price-body">
            <div class="starting-price">
              <div class="starting-price-label">Guest range</div>
              <div class="starting-price-amount">20 - 200 guests</div>
            </div>
            <div class="price-range">
              <div class="price-range-item">
                <div class="price-range-label">Basic</div>
                <div class="price-range-value">UGX 1M - 4M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">Middle</div>
                <div class="price-range-value">UGX 4M - 15M</div>
              </div>
              <div class="price-range-item">
                <div class="price-range-label">First</div>
                <div class="price-range-value">UGX 15M - 30M</div>
              </div>
            </div>
            <a href="#" class="service-cta" onclick="selectService('kuhingira')"
              >Book Kuhingira</a
            >
          </div>
        </div>

        <!-- Other Events -->
        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">✨</div>
            <h3>Other Events</h3>
          </div>
          <div class="service-price-body">
            <p>
              Bespoke décor for corporate events, anniversaries, engagements,
              award ceremonies, and any custom celebration you imagine.
            </p>
            <p class="service-note">
              No fixed price shown here — we tailor each design to your event
              and budget.
            </p>
            <a href="#" class="service-cta" onclick="selectService('other')"
              >Book Custom Event</a
            >
          </div>
        </div>
      </div>

      <!-- Detailed Pricing Table -->
      <div class="pricing-table-section">
        <div class="pricing-table-header">
          <h2>Complete Price List</h2>
          <p>Click on any service to see detailed pricing by package tier</p>
        </div>

        <!-- Wedding Pricing -->
        <div class="event-pricing-card">
          <div class="event-header" onclick="togglePricing(this)">
            <div class="event-title">
              <span class="event-icon">💒</span>
              Wedding Decoration Packages
            </div>
            <span class="toggle-icon">▼</span>
          </div>
          <div class="pricing-details">
            <!-- Basic Package -->
            <div class="class-section">
              <div class="class-title">
                1. Basic Package - Budget-Friendly Options
              </div>
              <div
                style="
                  margin-bottom: 1rem;
                  padding: 1rem;
                  background: rgba(255, 255, 255, 0.02);
                  border-radius: 10px;
                "
              >
                <strong>Description:</strong> This is the most budget-friendly
                option, ideal for couples who want a simple but beautiful event.
                Suitable for those looking for a simple wedding with minimal but
                elegant decor including simple floral arrangements, basic
                lighting, standard table settings, basic draping, and some
                personalized signage.
              </div>

              <!-- Kampala (Including Bweyogerere) -->
              <div
                class="package-row"
                style="grid-column: 1 / -1; margin-bottom: 2rem"
              >
                <div
                  style="
                    background: rgba(212, 175, 55, 0.1);
                    padding: 1rem;
                    border-radius: 10px;
                    margin-bottom: 1rem;
                  "
                >
                  <h4 style="color: var(--emerald); margin-bottom: 1rem">
                    Kampala (Including Bweyogerere)
                  </h4>
                  <div style="overflow-x: auto; margin: 1rem 0">
                    <table
                      style="
                        width: 100%;
                        border-collapse: collapse;
                        font-size: 0.9rem;
                      "
                    >
                      <thead>
                        <tr style="background: rgba(212, 175, 55, 0.1)">
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              text-align: left;
                            "
                          >
                            Class
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            200 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            300 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            500 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            1,000 Guests
                          </th>
                        </tr>
                      </thead>
                      <tbody>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Basic
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 3,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 4,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 7,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 15,000,000
                          </td>
                        </tr>
                        <tr style="background: rgba(255, 255, 255, 0.02)">
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Standard
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 4,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 6,750,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 11,250,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 22,500,000
                          </td>
                        </tr>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Premium
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 6,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 9,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 15,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 30,000,000
                          </td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                  <div
                    style="
                      display: flex;
                      gap: 0.5rem;
                      flex-wrap: wrap;
                      margin-top: 1rem;
                    "
                  >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'basic-200',
                          3000000,
                        )
                      "
                      >Basic 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'standard-200',
                          4500000,
                        )
                      "
                      >Standard 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'premium-200',
                          6000000,
                        )
                      "
                      >Premium 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'basic-300',
                          4500000,
                        )
                      "
                      >Basic 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'standard-300',
                          6750000,
                        )
                      "
                      >Standard 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'premium-300',
                          9000000,
                        )
                      "
                      >Premium 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'basic-500',
                          7500000,
                        )
                      "
                      >Basic 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'standard-500',
                          11250000,
                        )
                      "
                      >Standard 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'premium-500',
                          15000000,
                        )
                      "
                      >Premium 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'basic-1000',
                          15000000,
                        )
                      "
                      >Basic 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'standard-1000',
                          22500000,
                        )
                      "
                      >Standard 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-basic',
                          'premium-1000',
                          30000000,
                        )
                      "
                      >Premium 1000</a
                    >
                  </div>
                </div>

                <div
                  style="
                    background: rgba(171, 131, 58, 0.1);
                    padding: 1rem;
                    border-radius: 10px;
                  "
                >
                  <h4 style="color: var(--mint); margin-bottom: 1rem">
                    Upcountry (Outside Kampala)
                  </h4>
                  <div style="overflow-x: auto; margin: 1rem 0">
                    <table
                      style="
                        width: 100%;
                        border-collapse: collapse;
                        font-size: 0.9rem;
                      "
                    >
                      <thead>
                        <tr style="background: rgba(212, 175, 55, 0.1)">
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              text-align: left;
                            "
                          >
                            Class
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            200 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            300 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            500 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            1,000 Guests
                          </th>
                        </tr>
                      </thead>
                      <tbody>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Basic
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 2,250,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 3,375,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 5,625,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 11,250,000
                          </td>
                        </tr>
                        <tr style="background: rgba(255, 255, 255, 0.02)">
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Standard
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 3,375,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 5,062,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 8,437,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 16,875,000
                          </td>
                        </tr>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Premium
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 4,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 6,750,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 11,250,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 22,500,000
                          </td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                  <div
                    style="
                      display: flex;
                      gap: 0.5rem;
                      flex-wrap: wrap;
                      margin-top: 1rem;
                    "
                  >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'basic-200',
                          2250000,
                        )
                      "
                      >Basic 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'standard-200',
                          3375000,
                        )
                      "
                      >Standard 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'premium-200',
                          4500000,
                        )
                      "
                      >Premium 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'basic-300',
                          3375000,
                        )
                      "
                      >Basic 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'standard-300',
                          5062000,
                        )
                      "
                      >Standard 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'premium-300',
                          6750000,
                        )
                      "
                      >Premium 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'basic-500',
                          5625000,
                        )
                      "
                      >Basic 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'standard-500',
                          8437000,
                        )
                      "
                      >Standard 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'premium-500',
                          11250000,
                        )
                      "
                      >Premium 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'basic-1000',
                          11250000,
                        )
                      "
                      >Basic 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'standard-1000',
                          16875000,
                        )
                      "
                      >Standard 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-basic',
                          'premium-1000',
                          22500000,
                        )
                      "
                      >Premium 1000</a
                    >
                  </div>
                </div>
              </div>
            </div>

            <!-- Middle Class Package -->
            <div class="class-section">
              <div class="class-title">
                2. Middle Class Package - Mid-Range Options
              </div>
              <div
                style="
                  margin-bottom: 1rem;
                  padding: 1rem;
                  background: rgba(255, 255, 255, 0.02);
                  border-radius: 10px;
                "
              >
                <strong>Description:</strong> This package offers a more upscale
                experience than the Basic Package but still maintains reasonable
                affordability. A more polished and sophisticated wedding, with
                some higher-end elements including premium floral arrangements,
                full venue draping, better lighting, customized table settings,
                themed backdrops, and personalized signage.
              </div>

              <!-- Kampala (Including Bweyogerere) -->
              <div
                class="package-row"
                style="grid-column: 1 / -1; margin-bottom: 2rem"
              >
                <div
                  style="
                    background: rgba(212, 175, 55, 0.1);
                    padding: 1rem;
                    border-radius: 10px;
                    margin-bottom: 1rem;
                  "
                >
                  <h4 style="color: var(--emerald); margin-bottom: 1rem">
                    Kampala (Including Bweyogerere)
                  </h4>
                  <div style="overflow-x: auto; margin: 1rem 0">
                    <table
                      style="
                        width: 100%;
                        border-collapse: collapse;
                        font-size: 0.9rem;
                      "
                    >
                      <thead>
                        <tr style="background: rgba(212, 175, 55, 0.1)">
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              text-align: left;
                            "
                          >
                            Class
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            200 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            300 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            500 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            1,000 Guests
                          </th>
                        </tr>
                      </thead>
                      <tbody>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Basic
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 4,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 6,750,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 11,250,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 22,500,000
                          </td>
                        </tr>
                        <tr style="background: rgba(255, 255, 255, 0.02)">
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Standard
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 6,750,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 10,125,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 16,875,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 33,750,000
                          </td>
                        </tr>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Premium
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 11,250,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 16,875,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 28,125,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 56,250,000
                          </td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                  <div
                    style="
                      display: flex;
                      gap: 0.5rem;
                      flex-wrap: wrap;
                      margin-top: 1rem;
                    "
                  >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'basic-200',
                          4500000,
                        )
                      "
                      >Basic 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'standard-200',
                          6750000,
                        )
                      "
                      >Standard 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'premium-200',
                          11250000,
                        )
                      "
                      >Premium 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'basic-300',
                          6750000,
                        )
                      "
                      >Basic 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'standard-300',
                          10125000,
                        )
                      "
                      >Standard 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'premium-300',
                          16875000,
                        )
                      "
                      >Premium 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'basic-500',
                          11250000,
                        )
                      "
                      >Basic 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'standard-500',
                          16875000,
                        )
                      "
                      >Standard 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'premium-500',
                          28125000,
                        )
                      "
                      >Premium 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'basic-1000',
                          22500000,
                        )
                      "
                      >Basic 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'standard-1000',
                          33750000,
                        )
                      "
                      >Standard 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-middle',
                          'premium-1000',
                          56250000,
                        )
                      "
                      >Premium 1000</a
                    >
                  </div>
                </div>

                <div
                  style="
                    background: rgba(171, 131, 58, 0.1);
                    padding: 1rem;
                    border-radius: 10px;
                  "
                >
                  <h4 style="color: var(--mint); margin-bottom: 1rem">
                    Upcountry (Outside Kampala)
                  </h4>
                  <div style="overflow-x: auto; margin: 1rem 0">
                    <table
                      style="
                        width: 100%;
                        border-collapse: collapse;
                        font-size: 0.9rem;
                      "
                    >
                      <thead>
                        <tr style="background: rgba(212, 175, 55, 0.1)">
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              text-align: left;
                            "
                          >
                            Class
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            200 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            300 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            500 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            1,000 Guests
                          </th>
                        </tr>
                      </thead>
                      <tbody>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Basic
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 6,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 9,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 15,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 30,000,000
                          </td>
                        </tr>
                        <tr style="background: rgba(255, 255, 255, 0.02)">
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Standard
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 9,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 13,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 22,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 45,000,000
                          </td>
                        </tr>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Premium
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 15,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 22,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 37,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 75,000,000
                          </td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                  <div
                    style="
                      display: flex;
                      gap: 0.5rem;
                      flex-wrap: wrap;
                      margin-top: 1rem;
                    "
                  >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'basic-200',
                          6000000,
                        )
                      "
                      >Basic 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'standard-200',
                          9000000,
                        )
                      "
                      >Standard 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'premium-200',
                          15000000,
                        )
                      "
                      >Premium 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'basic-300',
                          9000000,
                        )
                      "
                      >Basic 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'standard-300',
                          13500000,
                        )
                      "
                      >Standard 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'premium-300',
                          22500000,
                        )
                      "
                      >Premium 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'basic-500',
                          15000000,
                        )
                      "
                      >Basic 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'standard-500',
                          22500000,
                        )
                      "
                      >Standard 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'premium-500',
                          37500000,
                        )
                      "
                      >Premium 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'basic-1000',
                          30000000,
                        )
                      "
                      >Basic 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'standard-1000',
                          45000000,
                        )
                      "
                      >Standard 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-middle',
                          'premium-1000',
                          75000000,
                        )
                      "
                      >Premium 1000</a
                    >
                  </div>
                </div>
              </div>
            </div>

            <!-- First Class Package -->
            <div class="class-section">
              <div class="class-title">
                3. First Class Package - Luxury Options
              </div>
              <div
                style="
                  margin-bottom: 1rem;
                  padding: 1rem;
                  background: rgba(255, 255, 255, 0.02);
                  border-radius: 10px;
                "
              >
                <strong>Description:</strong> This is the luxury package for
                couples who want to create an extravagant and unforgettable
                wedding experience. For couples who want a lavish and
                extravagant wedding including high-end floral arrangements,
                luxury draping, customized lighting, grand floral arches,
                custom-designed photo booths, and exclusive decor.
              </div>

              <!-- Kampala (Including Bweyogerere) -->
              <div
                class="package-row"
                style="grid-column: 1 / -1; margin-bottom: 2rem"
              >
                <div
                  style="
                    background: rgba(212, 175, 55, 0.1);
                    padding: 1rem;
                    border-radius: 10px;
                    margin-bottom: 1rem;
                  "
                >
                  <h4 style="color: var(--emerald); margin-bottom: 1rem">
                    Kampala (Including Bweyogerere)
                  </h4>
                  <div style="overflow-x: auto; margin: 1rem 0">
                    <table
                      style="
                        width: 100%;
                        border-collapse: collapse;
                        font-size: 0.9rem;
                      "
                    >
                      <thead>
                        <tr style="background: rgba(212, 175, 55, 0.1)">
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              text-align: left;
                            "
                          >
                            Class
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            200 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            300 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            500 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            1,000 Guests
                          </th>
                        </tr>
                      </thead>
                      <tbody>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Basic
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 9,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 13,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 22,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 45,000,000
                          </td>
                        </tr>
                        <tr style="background: rgba(255, 255, 255, 0.02)">
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Standard
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 13,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 20,250,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 33,750,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 67,500,000
                          </td>
                        </tr>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Premium
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 22,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 33,750,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 56,250,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 112,500,000
                          </td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                  <div
                    style="
                      display: flex;
                      gap: 0.5rem;
                      flex-wrap: wrap;
                      margin-top: 1rem;
                    "
                  >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'basic-200',
                          9000000,
                        )
                      "
                      >Basic 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'standard-200',
                          13500000,
                        )
                      "
                      >Standard 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'premium-200',
                          22500000,
                        )
                      "
                      >Premium 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'basic-300',
                          13500000,
                        )
                      "
                      >Basic 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'standard-300',
                          20250000,
                        )
                      "
                      >Standard 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'premium-300',
                          33750000,
                        )
                      "
                      >Premium 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'basic-500',
                          22500000,
                        )
                      "
                      >Basic 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'standard-500',
                          33750000,
                        )
                      "
                      >Standard 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'premium-500',
                          56250000,
                        )
                      "
                      >Premium 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'basic-1000',
                          45000000,
                        )
                      "
                      >Basic 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'standard-1000',
                          67500000,
                        )
                      "
                      >Standard 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'kampala-first',
                          'premium-1000',
                          112500000,
                        )
                      "
                      >Premium 1000</a
                    >
                  </div>
                </div>

                <div
                  style="
                    background: rgba(171, 131, 58, 0.1);
                    padding: 1rem;
                    border-radius: 10px;
                  "
                >
                  <h4 style="color: var(--mint); margin-bottom: 1rem">
                    Upcountry (Outside Kampala)
                  </h4>
                  <div style="overflow-x: auto; margin: 1rem 0">
                    <table
                      style="
                        width: 100%;
                        border-collapse: collapse;
                        font-size: 0.9rem;
                      "
                    >
                      <thead>
                        <tr style="background: rgba(212, 175, 55, 0.1)">
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              text-align: left;
                            "
                          >
                            Class
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            200 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            300 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            500 Guests
                          </th>
                          <th
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            1,000 Guests
                          </th>
                        </tr>
                      </thead>
                      <tbody>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Basic
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 9,000,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 13,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 22,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 45,000,000
                          </td>
                        </tr>
                        <tr style="background: rgba(255, 255, 255, 0.02)">
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Standard
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 13,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 20,250,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 33,750,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 67,500,000
                          </td>
                        </tr>
                        <tr>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                              font-weight: bold;
                            "
                          >
                            Premium
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 22,500,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 33,750,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 56,250,000
                          </td>
                          <td
                            style="
                              padding: 0.5rem;
                              border: 1px solid rgba(212, 175, 55, 0.2);
                            "
                          >
                            UGX 112,500,000
                          </td>
                        </tr>
                      </tbody>
                    </table>
                  </div>
                  <div
                    style="
                      display: flex;
                      gap: 0.5rem;
                      flex-wrap: wrap;
                      margin-top: 1rem;
                    "
                  >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'basic-200',
                          12000000,
                        )
                      "
                      >Basic 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'standard-200',
                          18000000,
                        )
                      "
                      >Standard 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'premium-200',
                          30000000,
                        )
                      "
                      >Premium 200</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'basic-300',
                          18000000,
                        )
                      "
                      >Basic 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'standard-300',
                          27000000,
                        )
                      "
                      >Standard 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'premium-300',
                          45000000,
                        )
                      "
                      >Premium 300</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'basic-500',
                          30000000,
                        )
                      "
                      >Basic 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'standard-500',
                          45000000,
                        )
                      "
                      >Standard 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'premium-500',
                          75000000,
                        )
                      "
                      >Premium 500</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'basic-1000',
                          60000000,
                        )
                      "
                      >Basic 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'standard-1000',
                          90000000,
                        )
                      "
                      >Standard 1000</a
                    >
                    <a
                      href="#"
                      class="book-now-btn"
                      onclick="
                        bookPackage(
                          'wedding',
                          'upcountry-first',
                          'premium-1000',
                          150000000,
                        )
                      "
                      >Premium 1000</a
                    >
                  </div>
                </div>
              </div>
            </div>

            <!-- Package Details -->
            <div class="class-section">
              <div class="class-title">Package Details:</div>
              <div
                style="
                  padding: 1rem;
                  background: rgba(255, 255, 255, 0.02);
                  border-radius: 10px;
                "
              >
                <div style="margin-bottom: 1rem">
                  <strong>Basic Package:</strong> Budget-Friendly. Simple floral
                  arrangements, basic lighting, standard table settings, basic
                  draping, and some personalized signage.
                </div>
                <div style="margin-bottom: 1rem">
                  <strong>Standard Package:</strong> Mid-Range. Premium floral
                  arrangements, full venue draping, better lighting, customized
                  table settings, themed backdrops, and personalized signage.
                </div>
                <div>
                  <strong>Premium Package:</strong> Luxury Experience. High-end
                  floral arrangements, luxury draping, customized lighting,
                  grand floral arches, custom-designed photo booths, and
                  exclusive decor.
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Introduction Pricing -->
        <div class="event-pricing-card">
          <div class="event-header" onclick="togglePricing(this)">
            <div class="event-title">
              <span class="event-icon">🎊</span>
              Introduction (Kwangula) Decoration Packages
            </div>
            <span class="toggle-icon">▼</span>
          </div>
          <div class="pricing-details">
            <!-- Basic Birthday Package -->
            <div class="class-section">
              <div class="class-title">
                Basic Package - UGX 30,000 to UGX 80,000
              </div>

              <!-- Basic 1 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">A. Basic 1 (UGX 30,000)</div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>50 Guests: UGX 1,500,000</div>
                    <div>200 Guests: UGX 6,000,000</div>
                    <div>500 Guests: UGX 15,000,000</div>
                    <div>1,000 Guests: UGX 30,000,000</div>
                    <div>2,000 Guests: UGX 60,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic1', '50', 1500000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic1', '200', 6000000)
                    "
                    >200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic1', '500', 15000000)
                    "
                    >500 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic1', '1000', 30000000)
                    "
                    >1,000 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic1', '2000', 60000000)
                    "
                    >2,000 Guests</a
                  >
                </div>
              </div>

              <!-- Basic 2 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">B. Basic 2 (UGX 50,000)</div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>50 Guests: UGX 2,500,000</div>
                    <div>200 Guests: UGX 10,000,000</div>
                    <div>500 Guests: UGX 25,000,000</div>
                    <div>1,000 Guests: UGX 50,000,000</div>
                    <div>2,000 Guests: UGX 100,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic2', '50', 2500000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic2', '200', 10000000)
                    "
                    >200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic2', '500', 25000000)
                    "
                    >500 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic2', '1000', 50000000)
                    "
                    >1,000 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic2', '2000', 100000000)
                    "
                    >2,000 Guests</a
                  >
                </div>
              </div>

              <!-- Basic 3 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">C. Basic 3 (UGX 80,000)</div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>50 Guests: UGX 4,000,000</div>
                    <div>200 Guests: UGX 16,000,000</div>
                    <div>500 Guests: UGX 40,000,000</div>
                    <div>1,000 Guests: UGX 80,000,000</div>
                    <div>2,000 Guests: UGX 160,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic3', '50', 4000000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic3', '200', 16000000)
                    "
                    >200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic3', '500', 40000000)
                    "
                    >500 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic3', '1000', 80000000)
                    "
                    >1,000 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'basic3', '2000', 160000000)
                    "
                    >2,000 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Standard Birthday Package -->
            <div class="class-section">
              <div class="class-title">
                Standard Package - UGX 70,000 to UGX 120,000
              </div>

              <!-- Standard 1 -->
              <div class="package-row">
                <div class="package-item standard" style="grid-column: 1 / -1">
                  <div class="package-name">A. Standard 1 (UGX 70,000)</div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>50 Guests: UGX 3,500,000</div>
                    <div>200 Guests: UGX 14,000,000</div>
                    <div>500 Guests: UGX 35,000,000</div>
                    <div>1,000 Guests: UGX 70,000,000</div>
                    <div>2,000 Guests: UGX 140,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard1', '50', 3500000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard1', '200', 14000000)
                    "
                    >200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard1', '500', 35000000)
                    "
                    >500 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard1', '1000', 70000000)
                    "
                    >1,000 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage(
                        'introduction',
                        'standard1',
                        '2000',
                        140000000,
                      )
                    "
                    >2,000 Guests</a
                  >
                </div>
              </div>

              <!-- Standard 2 -->
              <div class="package-row">
                <div class="package-item standard" style="grid-column: 1 / -1">
                  <div class="package-name">B. Standard 2 (UGX 90,000)</div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>50 Guests: UGX 4,500,000</div>
                    <div>200 Guests: UGX 18,000,000</div>
                    <div>500 Guests: UGX 45,000,000</div>
                    <div>1,000 Guests: UGX 90,000,000</div>
                    <div>2,000 Guests: UGX 180,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard2', '50', 4500000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard2', '200', 18000000)
                    "
                    >200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard2', '500', 45000000)
                    "
                    >500 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard2', '1000', 90000000)
                    "
                    >1,000 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage(
                        'introduction',
                        'standard2',
                        '2000',
                        180000000,
                      )
                    "
                    >2,000 Guests</a
                  >
                </div>
              </div>

              <!-- Standard 3 -->
              <div class="package-row">
                <div class="package-item standard" style="grid-column: 1 / -1">
                  <div class="package-name">C. Standard 3 (UGX 120,000)</div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>50 Guests: UGX 6,000,000</div>
                    <div>200 Guests: UGX 24,000,000</div>
                    <div>500 Guests: UGX 60,000,000</div>
                    <div>1,000 Guests: UGX 120,000,000</div>
                    <div>2,000 Guests: UGX 240,000,000 (Exceeds budget)</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard3', '50', 6000000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard3', '200', 24000000)
                    "
                    >200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'standard3', '500', 60000000)
                    "
                    >500 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage(
                        'introduction',
                        'standard3',
                        '1000',
                        120000000,
                      )
                    "
                    >1,000 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Premium Birthday Package -->
            <div class="class-section">
              <div class="class-title">
                Premium Package - UGX 150,000 to UGX 200,000
              </div>

              <!-- Premium 1 -->
              <div class="package-row">
                <div class="package-item premium" style="grid-column: 1 / -1">
                  <div class="package-name">A. Premium 1 (UGX 150,000)</div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>50 Guests: UGX 7,500,000</div>
                    <div>200 Guests: UGX 30,000,000</div>
                    <div>500 Guests: UGX 75,000,000</div>
                    <div>1,000 Guests: UGX 150,000,000</div>
                    <div>2,000 Guests: UGX 300,000,000 (Exceeds budget)</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'premium1', '50', 7500000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'premium1', '200', 30000000)
                    "
                    >200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'premium1', '500', 75000000)
                    "
                    >500 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'premium1', '1000', 150000000)
                    "
                    >1,000 Guests</a
                  >
                </div>
              </div>

              <!-- Premium 2 -->
              <div class="package-row">
                <div class="package-item premium" style="grid-column: 1 / -1">
                  <div class="package-name">B. Premium 2 (UGX 200,000)</div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>50 Guests: UGX 10,000,000</div>
                    <div>200 Guests: UGX 40,000,000</div>
                    <div>500 Guests: UGX 100,000,000</div>
                    <div>1,000 Guests: UGX 200,000,000</div>
                    <div>2,000 Guests: UGX 400,000,000 (Exceeds budget)</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'premium2', '50', 10000000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'premium2', '200', 40000000)
                    "
                    >200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'premium2', '500', 100000000)
                    "
                    >500 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('introduction', 'premium2', '1000', 200000000)
                    "
                    >1,000 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Summary Table -->
            <div class="class-section">
              <div class="class-title">Complete Pricing Table Summary:</div>
              <div style="overflow-x: auto; margin: 1rem 0">
                <table
                  style="
                    width: 100%;
                    border-collapse: collapse;
                    font-size: 0.9rem;
                  "
                >
                  <thead>
                    <tr style="background: rgba(212, 175, 55, 0.1)">
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          text-align: left;
                        "
                      >
                        Package
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        50 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        200 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        500 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        1,000 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        2,000 Guests
                      </th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 1 (UGX 30,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 6,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 15,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 30,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 60,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 2 (UGX 50,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 10,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 25,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 50,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 100,000,000
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 3 (UGX 80,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 4,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 16,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 40,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 80,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 160,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Standard 1 (UGX 70,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 3,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 14,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 35,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 70,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 140,000,000
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Standard 2 (UGX 90,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 4,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 18,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 45,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 90,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 180,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Standard 3 (UGX 120,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 6,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 24,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 60,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 120,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          color: red;
                        "
                      >
                        UGX 240,000,000 (Exceeds budget)
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Premium 1 (UGX 150,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 7,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 30,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 75,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 150,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          color: red;
                        "
                      >
                        UGX 300,000,000 (Exceeds budget)
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Premium 2 (UGX 200,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 10,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 40,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 100,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 200,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          color: red;
                        "
                      >
                        UGX 400,000,000 (Exceeds budget)
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>

        <!-- Kukyala Pricing -->
        <div class="event-pricing-card">
          <div class="event-header" onclick="togglePricing(this)">
            <div class="event-title">
              <span class="event-icon">💍</span>
              Kukyala (Traditional Introduction) Decoration Packages
            </div>
            <span class="toggle-icon">▼</span>
          </div>
          <div class="pricing-details">
            <!-- Basic Kukyala Package -->
            <div class="class-section">
              <div class="class-title">1. Basic Kukyala Package</div>

              <!-- Basic 1 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">A. Basic 1 (UGX 25,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Bako Setup (Traditional seating arrangement for
                    indoor/outdoor setup)<br />
                    Simple decorations (balloon garlands, flowers, basic table
                    settings)<br />
                    Fairy lights for atmosphere<br />
                    Simple stage setup with traditional backdrop<br />
                    Basic centerpieces for tables<br />
                    Traditional mats and cushions for seating<br />
                    Backdrop with simple floral or fabric draping
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 250,000</div>
                    <div>Price for 20 Guests: UGX 500,000</div>
                    <div>Price for 30 Guests: UGX 750,000</div>
                    <div>Price for 40 Guests: UGX 1,000,000</div>
                    <div>Price for 50 Guests: UGX 1,250,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'basic1', '10', 250000)"
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'basic1', '20', 500000)"
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'basic1', '30', 750000)"
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'basic1', '40', 1000000)"
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'basic1', '50', 1250000)"
                    >50 Guests</a
                  >
                </div>
              </div>

              <!-- Basic 2 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">B. Basic 2 (UGX 30,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Bako Setup (Traditional seating for indoor/outdoor setup)<br />
                    Upgraded decorations (balloon arches, floral
                    arrangements)<br />
                    LED string lights for lighting ambiance<br />
                    Upgraded stage setup with traditional fabrics and draping<br />
                    Medium-sized floral centerpieces<br />
                    Traditional mats and cushions for seating<br />
                    Backdrop with upgraded fabric or traditional elements
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 300,000</div>
                    <div>Price for 20 Guests: UGX 600,000</div>
                    <div>Price for 30 Guests: UGX 900,000</div>
                    <div>Price for 40 Guests: UGX 1,200,000</div>
                    <div>Price for 50 Guests: UGX 1,500,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'basic2', '10', 300000)"
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'basic2', '20', 600000)"
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'basic2', '30', 900000)"
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'basic2', '40', 1200000)"
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'basic2', '50', 1500000)"
                    >50 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Standard Kukyala Package -->
            <div class="class-section">
              <div class="class-title">2. Standard Kukyala Package</div>

              <!-- Standard 1 -->
              <div class="package-row">
                <div class="package-item standard" style="grid-column: 1 / -1">
                  <div class="package-name">A. Standard 1 (UGX 40,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Premium Bako Setup (Indoor or outdoor setup with traditional
                    seating)<br />
                    Luxury floral decorations (arrangements for tables,
                    entrance, and stage)<br />
                    LED lighting (chandeliers or string lights for the
                    atmosphere)<br />
                    Custom-designed stage with floral arrangements and
                    traditional elements<br />
                    Elegant table settings (plates, cutlery, glasses)<br />
                    Traditional mats and comfortable cushions<br />
                    Upgraded backdrop with premium draping, fabrics, and floral
                    accents
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 400,000</div>
                    <div>Price for 20 Guests: UGX 800,000</div>
                    <div>Price for 30 Guests: UGX 1,200,000</div>
                    <div>Price for 40 Guests: UGX 1,600,000</div>
                    <div>Price for 50 Guests: UGX 2,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'standard1', '10', 400000)"
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'standard1', '20', 800000)"
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'standard1', '30', 1200000)"
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'standard1', '40', 1600000)"
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'standard1', '50', 2000000)"
                    >50 Guests</a
                  >
                </div>
              </div>

              <!-- Standard 2 -->
              <div class="package-row">
                <div class="package-item standard" style="grid-column: 1 / -1">
                  <div class="package-name">B. Standard 2 (UGX 50,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    High-end Bako Setup (Traditional seating for indoor/outdoor
                    setup with cushions)<br />
                    Full traditional and luxury decorations (balloon arches,
                    fabric draping, floral arrangements)<br />
                    Elegant LED lighting (chandeliers, string lights, or
                    uplights)<br />
                    High-end floral centerpieces (large arrangements for the
                    stage and tables)<br />
                    Customized backdrop with luxurious fabrics and traditional
                    decorations<br />
                    Comfortable seating arrangements (mats and cushions)<br />
                    Premium stage setup with floral and fabric elements, plus
                    traditional designs
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 500,000</div>
                    <div>Price for 20 Guests: UGX 1,000,000</div>
                    <div>Price for 30 Guests: UGX 1,500,000</div>
                    <div>Price for 40 Guests: UGX 2,000,000</div>
                    <div>Price for 50 Guests: UGX 2,500,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'standard2', '10', 500000)"
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'standard2', '20', 1000000)"
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'standard2', '30', 1500000)"
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'standard2', '40', 2000000)"
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('kukyala', 'standard2', '50', 2500000)"
                    >50 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Summary Table -->
            <div class="class-section">
              <div class="class-title">Summary of Kukyala Package Pricing:</div>
              <div style="overflow-x: auto; margin: 1rem 0">
                <table
                  style="
                    width: 100%;
                    border-collapse: collapse;
                    font-size: 0.9rem;
                  "
                >
                  <thead>
                    <tr style="background: rgba(212, 175, 55, 0.1)">
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          text-align: left;
                        "
                      >
                        Package
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        10 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        20 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        30 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        40 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        50 Guests
                      </th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 1 (UGX 25,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 250,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 750,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,250,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 2 (UGX 30,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 300,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 900,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,200,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,500,000
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Standard 1 (UGX 40,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 400,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 800,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,200,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Standard 2 (UGX 50,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,500,000
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>

            <!-- Package Breakdown -->
            <div class="class-section">
              <div class="class-title">Package Breakdown:</div>
              <div
                style="
                  padding: 1rem;
                  background: rgba(255, 255, 255, 0.02);
                  border-radius: 10px;
                "
              >
                <div style="margin-bottom: 1rem">
                  <strong>Indoor or Outdoor Setup:</strong> Bako setup with
                  traditional seating (mats and cushions).
                </div>
                <div style="margin-bottom: 1rem">
                  <strong>Decorations:</strong> Balloons, flowers, fairy lights,
                  stage and backdrop setups (simple or upgraded).
                </div>
                <div>
                  <strong>Stage Setup:</strong> Customizable, either simple or
                  premium with fabric draping, floral, and traditional designs.
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Birthday Pricing -->
        <div class="event-pricing-card">
          <div class="event-header" onclick="togglePricing(this)">
            <div class="event-title">
              <span class="event-icon">🎂</span>
              Birthday Decoration Packages — Price Based on 30,000 to 100,000
              UGX
            </div>
            <span class="toggle-icon">▼</span>
          </div>
          <div class="pricing-details">
            <!-- Basic Birthday Package -->
            <div class="class-section">
              <div class="class-title">1. Basic Birthday Package</div>

              <!-- Basic 1 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">A. Basic 1 (UGX 30,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Simple balloon decorations<br />
                    Basic floral arrangements (small centerpieces)<br />
                    Fairy lights or ambient string lights<br />
                    Basic draping (tablecloths, napkins, etc.)<br />
                    Standard table settings (plates, glasses)<br />
                    Birthday backdrop (simple design with balloons)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 5 Guests: UGX 150,000</div>
                    <div>Price for 20 Guests: UGX 600,000</div>
                    <div>Price for 50 Guests: UGX 1,500,000</div>
                    <div>Price for 100 Guests: UGX 3,000,000</div>
                    <div>Price for 200 Guests: UGX 6,000,000</div>
                    <div>Price for 500 Guests: UGX 15,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic1', '30k', 150000)"
                    >Select for 5 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic1', '30k', 600000)"
                    >Select for 20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic1', '30k', 1500000)"
                    >Select for 50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic1', '30k', 3000000)"
                    >Select for 100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic1', '30k', 6000000)"
                    >Select for 200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic1', '30k', 15000000)"
                    >Select for 500 Guests</a
                  >
                </div>
              </div>

              <!-- Basic 2 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">B. Basic 2 (UGX 40,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Larger balloon arches and decorations<br />
                    Upgraded floral arrangements (medium-sized centerpieces)<br />
                    LED lights or chandeliers for enhanced lighting<br />
                    Customized birthday backdrop with a theme of your choice<br />
                    Upgraded table settings (decorative plates, glasses, and
                    napkins)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 5 Guests: UGX 200,000</div>
                    <div>Price for 20 Guests: UGX 800,000</div>
                    <div>Price for 50 Guests: UGX 2,000,000</div>
                    <div>Price for 100 Guests: UGX 4,000,000</div>
                    <div>Price for 200 Guests: UGX 8,000,000</div>
                    <div>Price for 500 Guests: UGX 20,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic2', '40k', 200000)"
                    >Select for 5 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic2', '40k', 800000)"
                    >Select for 20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic2', '40k', 2000000)"
                    >Select for 50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic2', '40k', 4000000)"
                    >Select for 100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic2', '40k', 8000000)"
                    >Select for 200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic2', '40k', 20000000)"
                    >Select for 500 Guests</a
                  >
                </div>
              </div>

              <!-- Basic 3 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">C. Basic 3 (UGX 50,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Grand balloon arches and large balloon decorations<br />
                    High-end floral installations (grand centerpieces, aisle
                    flowers)<br />
                    Glam lighting (chandeliers, LED spotlights, string
                    lights)<br />
                    Full venue draping (complete coverage of stage and venue)<br />
                    Upgraded table settings (premium linen, fine tableware)<br />
                    Custom birthday backdrop with the guest of honor's name
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 5 Guests: UGX 250,000</div>
                    <div>Price for 20 Guests: UGX 1,000,000</div>
                    <div>Price for 50 Guests: UGX 2,500,000</div>
                    <div>Price for 100 Guests: UGX 5,000,000</div>
                    <div>Price for 200 Guests: UGX 10,000,000</div>
                    <div>Price for 500 Guests: UGX 25,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic3', '50k', 250000)"
                    >Select for 5 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic3', '50k', 1000000)"
                    >Select for 20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic3', '50k', 2500000)"
                    >Select for 50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic3', '50k', 5000000)"
                    >Select for 100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic3', '50k', 10000000)"
                    >Select for 200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'basic3', '50k', 25000000)"
                    >Select for 500 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Standard Birthday Package -->
            <div class="class-section">
              <div class="class-title">2. Standard Birthday Package</div>

              <!-- Standard 1 -->
              <div class="package-row">
                <div class="package-item standard" style="grid-column: 1 / -1">
                  <div class="package-name">A. Standard 1 (UGX 60,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Luxury balloon decorations (balloon wall or arches)<br />
                    Upgraded floral arrangements (large centerpieces)<br />
                    Themed lighting (LED, chandeliers, or colored spotlights)<br />
                    Customized birthday backdrop (designed according to the
                    theme)<br />
                    High-quality table settings (fancy napkins, plates, and
                    glasses)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 5 Guests: UGX 300,000</div>
                    <div>Price for 20 Guests: UGX 1,200,000</div>
                    <div>Price for 50 Guests: UGX 3,000,000</div>
                    <div>Price for 100 Guests: UGX 6,000,000</div>
                    <div>Price for 200 Guests: UGX 12,000,000</div>
                    <div>Price for 500 Guests: UGX 30,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard1', '60k', 300000)
                    "
                    >Select for 5 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard1', '60k', 1200000)
                    "
                    >Select for 20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard1', '60k', 3000000)
                    "
                    >Select for 50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard1', '60k', 6000000)
                    "
                    >Select for 100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard1', '60k', 12000000)
                    "
                    >Select for 200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard1', '60k', 30000000)
                    "
                    >Select for 500 Guests</a
                  >
                </div>
              </div>

              <!-- Standard 2 -->
              <div class="package-row">
                <div class="package-item standard" style="grid-column: 1 / -1">
                  <div class="package-name">B. Standard 2 (UGX 70,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Luxe balloon installations (balloon arches, garlands,
                    etc.)<br />
                    Premium floral designs (large arrangements, chandeliers with
                    flowers)<br />
                    Full lighting design (fairy lights, chandeliers, and LED)<br />
                    Exclusive birthday backdrop with personalized designs<br />
                    Premium table settings (china, silverware, crystal
                    glassware)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 5 Guests: UGX 350,000</div>
                    <div>Price for 20 Guests: UGX 1,400,000</div>
                    <div>Price for 50 Guests: UGX 3,500,000</div>
                    <div>Price for 100 Guests: UGX 7,000,000</div>
                    <div>Price for 200 Guests: UGX 14,000,000</div>
                    <div>Price for 500 Guests: UGX 35,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard2', '70k', 350000)
                    "
                    >Select for 5 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard2', '70k', 1400000)
                    "
                    >Select for 20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard2', '70k', 3500000)
                    "
                    >Select for 50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard2', '70k', 7000000)
                    "
                    >Select for 100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard2', '70k', 14000000)
                    "
                    >Select for 200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard2', '70k', 35000000)
                    "
                    >Select for 500 Guests</a
                  >
                </div>
              </div>

              <!-- Standard 3 -->
              <div class="package-row">
                <div class="package-item standard" style="grid-column: 1 / -1">
                  <div class="package-name">C. Standard 3 (UGX 80,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Luxurious balloon walls and themed balloon designs<br />
                    High-end floral arrangements (centerpieces, hanging
                    flowers)<br />
                    Full venue lighting (spotlights, chandeliers, ambient
                    lighting)<br />
                    Glamorous birthday backdrop with custom designs<br />
                    Exclusive table settings (luxury glassware, tablecloths, and
                    dinnerware)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 5 Guests: UGX 400,000</div>
                    <div>Price for 20 Guests: UGX 1,600,000</div>
                    <div>Price for 50 Guests: UGX 4,000,000</div>
                    <div>Price for 100 Guests: UGX 8,000,000</div>
                    <div>Price for 200 Guests: UGX 16,000,000</div>
                    <div>Price for 500 Guests: UGX 40,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard3', '80k', 400000)
                    "
                    >Select for 5 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard3', '80k', 1600000)
                    "
                    >Select for 20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard3', '80k', 4000000)
                    "
                    >Select for 50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard3', '80k', 8000000)
                    "
                    >Select for 100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard3', '80k', 16000000)
                    "
                    >Select for 200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'standard3', '80k', 40000000)
                    "
                    >Select for 500 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Premium Birthday Package -->
            <div class="class-section">
              <div class="class-title">3. Premium Birthday Package</div>

              <!-- Premium 1 -->
              <div class="package-row">
                <div class="package-item premium" style="grid-column: 1 / -1">
                  <div class="package-name">A. Premium 1 (UGX 90,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Grand balloon installations (wall designs, arches,
                    pillars)<br />
                    Exquisite floral arrangements (luxury flower walls,
                    chandeliers)<br />
                    Grand lighting setup (LED spotlights, chandeliers, and
                    ambient lighting)<br />
                    Custom birthday backdrop with personalized themes<br />
                    Premium table settings (luxury dinnerware, glassware,
                    napkins)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 5 Guests: UGX 450,000</div>
                    <div>Price for 20 Guests: UGX 1,800,000</div>
                    <div>Price for 50 Guests: UGX 4,500,000</div>
                    <div>Price for 100 Guests: UGX 9,000,000</div>
                    <div>Price for 200 Guests: UGX 18,000,000</div>
                    <div>Price for 500 Guests: UGX 45,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('birthday', 'premium1', '90k', 450000)"
                    >Select for 5 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium1', '90k', 1800000)
                    "
                    >Select for 20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium1', '90k', 4500000)
                    "
                    >Select for 50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium1', '90k', 9000000)
                    "
                    >Select for 100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium1', '90k', 18000000)
                    "
                    >Select for 200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium1', '90k', 45000000)
                    "
                    >Select for 500 Guests</a
                  >
                </div>
              </div>

              <!-- Premium 2 -->
              <div class="package-row">
                <div class="package-item premium" style="grid-column: 1 / -1">
                  <div class="package-name">B. Premium 2 (UGX 100,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Luxury balloon sculptures (themed balloon installations)<br />
                    High-end floral installations (floral chandeliers,
                    centerpieces)<br />
                    Exclusive lighting design (designer chandeliers,
                    professional light setups)<br />
                    Premium birthday backdrop (customized with lighting
                    effects)<br />
                    Exclusive premium table settings (fine china, gold-plated
                    utensils, crystal glasses)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 5 Guests: UGX 500,000</div>
                    <div>Price for 20 Guests: UGX 2,000,000</div>
                    <div>Price for 50 Guests: UGX 5,000,000</div>
                    <div>Price for 100 Guests: UGX 10,000,000</div>
                    <div>Price for 200 Guests: UGX 20,000,000</div>
                    <div>Price for 500 Guests: UGX 50,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium2', '100k', 500000)
                    "
                    >Select for 5 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium2', '100k', 2000000)
                    "
                    >Select for 20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium2', '100k', 5000000)
                    "
                    >Select for 50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium2', '100k', 10000000)
                    "
                    >Select for 100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium2', '100k', 20000000)
                    "
                    >Select for 200 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('birthday', 'premium2', '100k', 50000000)
                    "
                    >Select for 500 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Summary Table -->
            <div class="class-section">
              <div class="class-title">
                Summary of Birthday Package Pricing:
              </div>
              <div style="overflow-x: auto; margin: 1rem 0">
                <table
                  style="
                    width: 100%;
                    border-collapse: collapse;
                    font-size: 0.9rem;
                  "
                >
                  <thead>
                    <tr style="background: rgba(212, 175, 55, 0.1)">
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          text-align: left;
                        "
                      >
                        Package
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        5 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        20 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        50 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        100 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        200 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        500 Guests
                      </th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 1 (UGX 30,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 150,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 3,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 6,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 15,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 2 (UGX 40,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 200,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 800,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 4,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 8,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 20,000,000
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 3 (UGX 50,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 250,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 5,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 10,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 25,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Standard 1 (UGX 60,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 300,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,200,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 3,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 6,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 12,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 30,000,000
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Standard 2 (UGX 70,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 350,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,400,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 3,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 7,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 14,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 35,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Standard 3 (UGX 80,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 400,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 4,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 8,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 16,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 40,000,000
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Premium 1 (UGX 90,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 450,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,800,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 4,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 9,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 18,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 45,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Premium 2 (UGX 100,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 5,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 10,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 20,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 50,000,000
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>
          </div>
        </div>

        <!-- Bridal Shower Pricing -->
        <div class="event-pricing-card">
          <div class="event-header" onclick="togglePricing(this)">
            <div class="event-title">
              <span class="event-icon">👰</span>
              Bridal Shower Decoration Packages
            </div>
            <span class="toggle-icon">▼</span>
          </div>
          <div class="pricing-details">
            <!-- Basic Bridal Shower Package -->
            <div class="class-section">
              <div class="class-title">1. Basic Bridal Shower Package</div>

              <!-- Basic 1 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">A. Basic 1 (UGX 30,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Basic balloon decor (garlands, simple arches)<br />
                    Floral centerpieces for tables<br />
                    Standard bridal shower backdrop ("Bride to Be" or "Bridal
                    Shower" design)<br />
                    Standard table settings (plates, glasses, napkins)<br />
                    Soft lighting (fairy lights, basic LED lights)<br />
                    Traditional seating (cushions, mats for outdoor setups)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 15 Guests: UGX 450,000</div>
                    <div>Price for 20 Guests: UGX 600,000</div>
                    <div>Price for 30 Guests: UGX 900,000</div>
                    <div>Price for 40 Guests: UGX 1,200,000</div>
                    <div>Price for 50 Guests: UGX 1,500,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'basic1', '15', 450000)
                    "
                    >15 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'basic1', '20', 600000)
                    "
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'basic1', '30', 900000)
                    "
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'basic1', '40', 1200000)
                    "
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'basic1', '50', 1500000)
                    "
                    >50 Guests</a
                  >
                </div>
              </div>

              <!-- Basic 2 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">B. Basic 2 (UGX 35,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Upgraded balloon arrangements (balloon arches, larger
                    garlands)<br />
                    Customized bridal shower backdrop with bride's name or
                    wedding date<br />
                    Premium floral centerpieces for each table<br />
                    Luxury table settings (decorative plates, crystal glasses,
                    premium napkins)<br />
                    Chandeliers and LED lighting for ambiance<br />
                    Comfortable seating (outdoor cushions, chairs for indoor
                    setups)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 15 Guests: UGX 525,000</div>
                    <div>Price for 20 Guests: UGX 700,000</div>
                    <div>Price for 30 Guests: UGX 1,050,000</div>
                    <div>Price for 40 Guests: UGX 1,400,000</div>
                    <div>Price for 50 Guests: UGX 1,750,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'basic2', '15', 525000)
                    "
                    >15 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'basic2', '20', 700000)
                    "
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'basic2', '30', 1050000)
                    "
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'basic2', '40', 1400000)
                    "
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'basic2', '50', 1750000)
                    "
                    >50 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Premium Bridal Shower Package -->
            <div class="class-section">
              <div class="class-title">2. Premium Bridal Shower Package</div>

              <!-- Premium 1 -->
              <div class="package-row">
                <div class="package-item premium" style="grid-column: 1 / -1">
                  <div class="package-name">A. Premium 1 (UGX 40,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    High-end balloon decorations (luxury balloon arches, walls,
                    and custom designs)<br />
                    Elegant floral designs (large centerpieces, flowers at each
                    table, stage flowers)<br />
                    Luxury table settings (fine china, silverware, crystal
                    glasses)<br />
                    Chandeliers and spotlights for high-end lighting effects<br />
                    Exclusive bridal shower backdrop with elegant fabric and
                    decorations<br />
                    Luxe seating arrangements (comfortable lounge chairs for
                    indoor setups, outdoor seating for events)<br />
                    Custom photo booth setup with bridal props
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 15 Guests: UGX 600,000</div>
                    <div>Price for 20 Guests: UGX 800,000</div>
                    <div>Price for 30 Guests: UGX 1,200,000</div>
                    <div>Price for 40 Guests: UGX 1,600,000</div>
                    <div>Price for 50 Guests: UGX 2,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'premium1', '15', 600000)
                    "
                    >15 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'premium1', '20', 800000)
                    "
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'premium1', '30', 1200000)
                    "
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'premium1', '40', 1600000)
                    "
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'premium1', '50', 2000000)
                    "
                    >50 Guests</a
                  >
                </div>
              </div>

              <!-- Premium 2 -->
              <div class="package-row">
                <div class="package-item premium" style="grid-column: 1 / -1">
                  <div class="package-name">B. Premium 2 (UGX 45,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Exclusive bridal shower décor (luxurious balloon walls,
                    customized themes)<br />
                    High-end floral arrangements (centerpieces for tables,
                    flowers for the stage)<br />
                    Grand lighting (chandeliers, spotlights, colored lights)<br />
                    Custom bridal shower backdrop (high-quality fabric, drapes,
                    and LED lighting)<br />
                    Premium seating options (elegant lounge furniture or
                    cushioned chairs)<br />
                    Upgraded table settings (gold-plated utensils, fine crystal
                    glasses, and napkins)<br />
                    Luxury photo booth with custom props, elegant background,
                    and signage
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 15 Guests: UGX 675,000</div>
                    <div>Price for 20 Guests: UGX 900,000</div>
                    <div>Price for 30 Guests: UGX 1,350,000</div>
                    <div>Price for 40 Guests: UGX 1,800,000</div>
                    <div>Price for 50 Guests: UGX 2,250,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'premium2', '15', 675000)
                    "
                    >15 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'premium2', '20', 900000)
                    "
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'premium2', '30', 1350000)
                    "
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'premium2', '40', 1800000)
                    "
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('bridal-shower', 'premium2', '50', 2250000)
                    "
                    >50 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Summary Table -->
            <div class="class-section">
              <div class="class-title">Summary of Bridal Shower Pricing:</div>
              <div style="overflow-x: auto; margin: 1rem 0">
                <table
                  style="
                    width: 100%;
                    border-collapse: collapse;
                    font-size: 0.9rem;
                  "
                >
                  <thead>
                    <tr style="background: rgba(212, 175, 55, 0.1)">
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          text-align: left;
                        "
                      >
                        Package
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        15 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        20 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        30 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        40 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        50 Guests
                      </th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 1 (UGX 30,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 450,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 900,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,200,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,500,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 2 (UGX 35,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 525,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 700,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,050,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,400,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,750,000
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Premium 1 (UGX 40,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 800,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,200,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Premium 2 (UGX 45,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 675,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 900,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,350,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,800,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,250,000
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>

            <!-- Package Breakdown -->
            <div class="class-section">
              <div class="class-title">Package Breakdown:</div>
              <div
                style="
                  padding: 1rem;
                  background: rgba(255, 255, 255, 0.02);
                  border-radius: 10px;
                "
              >
                <div style="margin-bottom: 1rem">
                  <strong>Decorations:</strong> Balloon garlands, arches, floral
                  arrangements, custom backdrops.
                </div>
                <div style="margin-bottom: 1rem">
                  <strong>Seating:</strong> Comfortable lounge furniture for
                  indoor setups or mats and cushions for outdoor events.
                </div>
                <div style="margin-bottom: 1rem">
                  <strong>Lighting:</strong> Fairy lights, chandeliers,
                  spotlights, and custom lighting effects.
                </div>
                <div>
                  <strong>Photo Booth:</strong> Custom bridal props and
                  personalized setups.
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Baby Shower Pricing -->
        <div class="event-pricing-card">
          <div class="event-header" onclick="togglePricing(this)">
            <div class="event-title">
              <span class="event-icon">👶</span>
              Baby Shower Decoration Packages
            </div>
            <span class="toggle-icon">▼</span>
          </div>
          <div class="pricing-details">
            <!-- Basic Baby Shower Package -->
            <div class="class-section">
              <div class="class-title">1. Basic Baby Shower Package</div>

              <!-- Basic 1 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">A. Basic 1 (UGX 25,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Basic balloon decorations (balloon garlands, simple
                    arches)<br />
                    Floral centerpieces for tables<br />
                    Standard baby shower backdrop ("Welcome Baby" or "Baby
                    Shower" design)<br />
                    Standard table settings (plates, glasses, napkins)<br />
                    Soft lighting (fairy lights, basic LED lights)<br />
                    Traditional seating (cushions, mats for outdoor setups)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 250,000</div>
                    <div>Price for 15 Guests: UGX 375,000</div>
                    <div>Price for 20 Guests: UGX 500,000</div>
                    <div>Price for 30 Guests: UGX 750,000</div>
                    <div>Price for 40 Guests: UGX 1,000,000</div>
                    <div>Price for 50 Guests: UGX 1,250,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('baby-shower', 'basic1', '10', 250000)"
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('baby-shower', 'basic1', '15', 375000)"
                    >15 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('baby-shower', 'basic1', '20', 500000)"
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('baby-shower', 'basic1', '30', 750000)"
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'basic1', '40', 1000000)
                    "
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'basic1', '50', 1250000)
                    "
                    >50 Guests</a
                  >
                </div>
              </div>

              <!-- Basic 2 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">B. Basic 2 (UGX 30,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Upgraded balloon arrangements (balloon arches, larger
                    garlands)<br />
                    Customized baby shower backdrop with baby's name or gender
                    reveal<br />
                    Premium floral centerpieces for each table<br />
                    Luxury table settings (decorative plates, crystal glasses,
                    premium napkins)<br />
                    Chandeliers and LED lighting for ambiance<br />
                    Comfortable seating (outdoor cushions, chairs for indoor
                    setups)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 300,000</div>
                    <div>Price for 15 Guests: UGX 450,000</div>
                    <div>Price for 20 Guests: UGX 600,000</div>
                    <div>Price for 30 Guests: UGX 900,000</div>
                    <div>Price for 40 Guests: UGX 1,200,000</div>
                    <div>Price for 50 Guests: UGX 1,500,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('baby-shower', 'basic2', '10', 300000)"
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('baby-shower', 'basic2', '15', 450000)"
                    >15 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('baby-shower', 'basic2', '20', 600000)"
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('baby-shower', 'basic2', '30', 900000)"
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'basic2', '40', 1200000)
                    "
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'basic2', '50', 1500000)
                    "
                    >50 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Premium Baby Shower Package -->
            <div class="class-section">
              <div class="class-title">2. Premium Baby Shower Package</div>

              <!-- Premium 1 -->
              <div class="package-row">
                <div class="package-item premium" style="grid-column: 1 / -1">
                  <div class="package-name">A. Premium 1 (UGX 35,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    High-end balloon decorations (luxury balloon arches, walls,
                    and custom designs)<br />
                    Elegant floral designs (large centerpieces, flowers at each
                    table, stage flowers)<br />
                    Luxury table settings (fine china, silverware, crystal
                    glasses)<br />
                    Chandeliers and spotlights for high-end lighting effects<br />
                    Exclusive baby shower backdrop with elegant fabric and
                    decorations<br />
                    Luxe seating arrangements (comfortable lounge chairs for
                    indoor setups, outdoor seating for events)<br />
                    Custom photo booth setup with baby props
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 350,000</div>
                    <div>Price for 15 Guests: UGX 525,000</div>
                    <div>Price for 20 Guests: UGX 700,000</div>
                    <div>Price for 30 Guests: UGX 1,050,000</div>
                    <div>Price for 40 Guests: UGX 1,400,000</div>
                    <div>Price for 50 Guests: UGX 1,750,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium1', '10', 350000)
                    "
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium1', '15', 525000)
                    "
                    >15 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium1', '20', 700000)
                    "
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium1', '30', 1050000)
                    "
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium1', '40', 1400000)
                    "
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium1', '50', 1750000)
                    "
                    >50 Guests</a
                  >
                </div>
              </div>

              <!-- Premium 2 -->
              <div class="package-row">
                <div class="package-item premium" style="grid-column: 1 / -1">
                  <div class="package-name">B. Premium 2 (UGX 40,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Exclusive baby shower décor (luxurious balloon walls,
                    customized themes)<br />
                    High-end floral arrangements (centerpieces for tables,
                    flowers for the stage)<br />
                    Grand lighting (chandeliers, spotlights, colored lights)<br />
                    Custom baby shower backdrop (high-quality fabric, drapes,
                    and LED lighting)<br />
                    Premium seating options (elegant lounge furniture or
                    cushioned chairs)<br />
                    Upgraded table settings (gold-plated utensils, fine crystal
                    glasses, and napkins)<br />
                    Luxury photo booth with custom props, elegant background,
                    and signage
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 400,000</div>
                    <div>Price for 15 Guests: UGX 600,000</div>
                    <div>Price for 20 Guests: UGX 800,000</div>
                    <div>Price for 30 Guests: UGX 1,200,000</div>
                    <div>Price for 40 Guests: UGX 1,600,000</div>
                    <div>Price for 50 Guests: UGX 2,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium2', '10', 400000)
                    "
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium2', '15', 600000)
                    "
                    >15 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium2', '20', 800000)
                    "
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium2', '30', 1200000)
                    "
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium2', '40', 1600000)
                    "
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('baby-shower', 'premium2', '50', 2000000)
                    "
                    >50 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Summary Table -->
            <div class="class-section">
              <div class="class-title">Summary of Baby Shower Pricing:</div>
              <div style="overflow-x: auto; margin: 1rem 0">
                <table
                  style="
                    width: 100%;
                    border-collapse: collapse;
                    font-size: 0.9rem;
                  "
                >
                  <thead>
                    <tr style="background: rgba(212, 175, 55, 0.1)">
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          text-align: left;
                        "
                      >
                        Package
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        10 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        15 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        20 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        30 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        40 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        50 Guests
                      </th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 1 (UGX 25,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 250,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 375,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 750,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,250,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 2 (UGX 30,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 300,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 450,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 900,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,200,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,500,000
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Premium 1 (UGX 35,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 350,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 525,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 700,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,050,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,400,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,750,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Premium 2 (UGX 40,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 400,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 800,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,200,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,000,000
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>

            <!-- Package Breakdown -->
            <div class="class-section">
              <div class="class-title">Package Breakdown:</div>
              <div
                style="
                  padding: 1rem;
                  background: rgba(255, 255, 255, 0.02);
                  border-radius: 10px;
                "
              >
                <div style="margin-bottom: 1rem">
                  <strong>Decorations:</strong> Balloon garlands, arches, floral
                  arrangements, custom backdrops.
                </div>
                <div style="margin-bottom: 1rem">
                  <strong>Seating:</strong> Comfortable lounge furniture for
                  indoor setups or mats and cushions for outdoor events.
                </div>
                <div style="margin-bottom: 1rem">
                  <strong>Lighting:</strong> Fairy lights, chandeliers,
                  spotlights, and custom lighting effects.
                </div>
                <div>
                  <strong>Photo Booth:</strong> Custom baby props and
                  personalized setups.
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Engagement Party Pricing -->
        <div class="event-pricing-card">
          <div class="event-header" onclick="togglePricing(this)">
            <div class="event-title">
              <span class="event-icon">💕</span>
              Engagement Party Decoration Packages
            </div>
            <span class="toggle-icon">▼</span>
          </div>
          <div class="pricing-details">
            <!-- Basic Engagement Party Package -->
            <div class="class-section">
              <div class="class-title">1. Basic Engagement Party Package</div>

              <!-- Basic 1 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">A. Basic 1 (UGX 35,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Balloon decorations (archways, garlands)<br />
                    Themed engagement backdrop with decorative fabrics<br />
                    Standard lighting (fairy lights, string lights)<br />
                    Table settings (plates, glasses, napkins)<br />
                    Floral centerpieces for tables
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 350,000</div>
                    <div>Price for 20 Guests: UGX 700,000</div>
                    <div>Price for 30 Guests: UGX 1,050,000</div>
                    <div>Price for 40 Guests: UGX 1,400,000</div>
                    <div>Price for 50 Guests: UGX 1,750,000</div>
                    <div>Price for 60 Guests: UGX 2,100,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic1', '10', 350000)"
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic1', '20', 700000)"
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic1', '30', 1050000)"
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic1', '40', 1400000)"
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic1', '50', 1750000)"
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic1', '60', 2100000)"
                    >60 Guests</a
                  >
                </div>
              </div>

              <!-- Basic 2 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">B. Basic 2 (UGX 45,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Upgraded balloon arrangements (balloon walls, elegant
                    arches)<br />
                    Customized engagement backdrop with the couple's names or
                    photo<br />
                    Elegant floral centerpieces<br />
                    Premium lighting design (chandeliers, LED uplighting)<br />
                    Comfortable seating arrangements (comfortable chairs or
                    cushions for outdoor setups)<br />
                    Luxury table settings (plates, napkins, and glasses)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 450,000</div>
                    <div>Price for 20 Guests: UGX 900,000</div>
                    <div>Price for 30 Guests: UGX 1,350,000</div>
                    <div>Price for 40 Guests: UGX 1,800,000</div>
                    <div>Price for 50 Guests: UGX 2,250,000</div>
                    <div>Price for 60 Guests: UGX 2,700,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic2', '10', 450000)"
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic2', '20', 900000)"
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic2', '30', 1350000)"
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic2', '40', 1800000)"
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic2', '50', 2250000)"
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('engagement', 'basic2', '60', 2700000)"
                    >60 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Premium Engagement Party Package -->
            <div class="class-section">
              <div class="class-title">2. Premium Engagement Party Package</div>

              <!-- Premium 1 -->
              <div class="package-row">
                <div class="package-item premium" style="grid-column: 1 / -1">
                  <div class="package-name">A. Premium 1 (UGX 50,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Grand balloon installations (arches, balloon walls)<br />
                    Premium floral designs (large arrangements for tables and
                    stage)<br />
                    Luxury lighting (chandeliers, colored spotlights)<br />
                    Custom engagement backdrop with fabrics, lights, and
                    designs<br />
                    Exclusive seating options (comfortable chairs, cushions)<br />
                    Upgraded table settings (china plates, crystal glasses)<br />
                    Custom photo booth with personalized props
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 500,000</div>
                    <div>Price for 20 Guests: UGX 1,000,000</div>
                    <div>Price for 30 Guests: UGX 1,500,000</div>
                    <div>Price for 40 Guests: UGX 2,000,000</div>
                    <div>Price for 50 Guests: UGX 2,500,000</div>
                    <div>Price for 60 Guests: UGX 3,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium1', '10', 500000)
                    "
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium1', '20', 1000000)
                    "
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium1', '30', 1500000)
                    "
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium1', '40', 2000000)
                    "
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium1', '50', 2500000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium1', '60', 3000000)
                    "
                    >60 Guests</a
                  >
                </div>
              </div>

              <!-- Premium 2 -->
              <div class="package-row">
                <div class="package-item premium" style="grid-column: 1 / -1">
                  <div class="package-name">B. Premium 2 (UGX 60,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Luxury balloon wall installations with custom themes<br />
                    High-end floral installations (large centerpieces and floral
                    arrangements for the stage)<br />
                    Grand lighting design (premium chandeliers, spotlights,
                    colored lighting)<br />
                    Custom engagement backdrop with high-end fabric draping,
                    lights, and floral accents<br />
                    Exclusive table settings (gold-plated utensils, luxury
                    glassware)<br />
                    Luxe seating arrangements (elegant lounge chairs or
                    cushioned seating)<br />
                    Premium photo booth setup with custom props, background, and
                    branding
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 600,000</div>
                    <div>Price for 20 Guests: UGX 1,200,000</div>
                    <div>Price for 30 Guests: UGX 1,800,000</div>
                    <div>Price for 40 Guests: UGX 2,400,000</div>
                    <div>Price for 50 Guests: UGX 3,000,000</div>
                    <div>Price for 60 Guests: UGX 3,600,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium2', '10', 600000)
                    "
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium2', '20', 1200000)
                    "
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium2', '30', 1800000)
                    "
                    >30 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium2', '40', 2400000)
                    "
                    >40 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium2', '50', 3000000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('engagement', 'premium2', '60', 3600000)
                    "
                    >60 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Summary Table -->
            <div class="class-section">
              <div class="class-title">
                Summary of Engagement Party Pricing:
              </div>
              <div style="overflow-x: auto; margin: 1rem 0">
                <table
                  style="
                    width: 100%;
                    border-collapse: collapse;
                    font-size: 0.9rem;
                  "
                >
                  <thead>
                    <tr style="background: rgba(212, 175, 55, 0.1)">
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          text-align: left;
                        "
                      >
                        Package
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        10 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        20 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        30 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        40 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        50 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        60 Guests
                      </th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 1 (UGX 35,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 350,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 700,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,050,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,400,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,750,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,100,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 2 (UGX 45,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 450,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 900,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,350,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,800,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,250,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,700,000
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Premium 1 (UGX 50,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 3,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Premium 2 (UGX 60,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,200,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,800,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,400,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 3,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 3,600,000
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>

            <!-- Package Breakdown -->
            <div class="class-section">
              <div class="class-title">Package Breakdown:</div>
              <div
                style="
                  padding: 1rem;
                  background: rgba(255, 255, 255, 0.02);
                  border-radius: 10px;
                "
              >
                <div style="margin-bottom: 1rem">
                  <strong>Decorations:</strong> Balloon garlands, arches, themed
                  backdrops, floral centerpieces.
                </div>
                <div style="margin-bottom: 1rem">
                  <strong>Seating:</strong> Comfortable chairs or traditional
                  seating with mats and cushions for outdoor setups.
                </div>
                <div style="margin-bottom: 1rem">
                  <strong>Lighting:</strong> LED chandeliers, spotlights, fairy
                  lights.
                </div>
                <div>
                  <strong>Photo Booth:</strong> Customizable with props and
                  background to match the engagement theme.
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Graduation Party Pricing -->
        <div class="event-pricing-card">
          <div class="event-header" onclick="togglePricing(this)">
            <div class="event-title">
              <span class="event-icon">🎓</span>
              Graduation Party Decoration Packages
            </div>
            <span class="toggle-icon">▼</span>
          </div>
          <div class="pricing-details">
            <!-- Basic Graduation Package -->
            <div class="class-section">
              <div class="class-title">1. Basic Graduation Package</div>

              <!-- Basic 1 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">A. Basic 1 (UGX 30,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Graduation-themed decorations (balloons, banners, and
                    streamers)<br />
                    Basic backdrop setup with graduation elements (caps and
                    gowns theme)<br />
                    Simple floral arrangements (centerpieces for tables)<br />
                    Traditional mats or standard seating (for outdoor setups)<br />
                    Fairy lights or simple LED lighting for ambiance<br />
                    Standard table settings (plates, glasses, and basic napkins)
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 300,000</div>
                    <div>Price for 20 Guests: UGX 600,000</div>
                    <div>Price for 50 Guests: UGX 1,500,000</div>
                    <div>Price for 100 Guests: UGX 3,000,000</div>
                    <div>Price for 200 Guests: UGX 6,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('graduation', 'basic1', '10', 300000)"
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('graduation', 'basic1', '20', 600000)"
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('graduation', 'basic1', '50', 1500000)"
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'basic1', '100', 3000000)
                    "
                    >100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'basic1', '200', 6000000)
                    "
                    >200 Guests</a
                  >
                </div>
              </div>

              <!-- Basic 2 -->
              <div class="package-row">
                <div class="package-item basic" style="grid-column: 1 / -1">
                  <div class="package-name">B. Basic 2 (UGX 40,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Graduation-themed decorations with balloon arches and
                    streamers<br />
                    Customized graduation backdrop (caps, diplomas, and class
                    year theme)<br />
                    Upgraded floral centerpieces for tables and stages<br />
                    Standard LED lights or chandeliers for lighting<br />
                    Comfortable seating (traditional mats with cushions for
                    outdoor setups, or chairs for indoor)<br />
                    Upgraded table settings (decorative plates, glasses, and
                    napkins)<br />
                    Graduation photo booth setup with props
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 400,000</div>
                    <div>Price for 20 Guests: UGX 800,000</div>
                    <div>Price for 50 Guests: UGX 2,000,000</div>
                    <div>Price for 100 Guests: UGX 4,000,000</div>
                    <div>Price for 200 Guests: UGX 8,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('graduation', 'basic2', '10', 400000)"
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('graduation', 'basic2', '20', 800000)"
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="bookPackage('graduation', 'basic2', '50', 2000000)"
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'basic2', '100', 4000000)
                    "
                    >100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'basic2', '200', 8000000)
                    "
                    >200 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Standard Graduation Package -->
            <div class="class-section">
              <div class="class-title">2. Standard Graduation Package</div>

              <!-- Standard 1 -->
              <div class="package-row">
                <div class="package-item standard" style="grid-column: 1 / -1">
                  <div class="package-name">A. Standard 1 (UGX 40,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Luxury graduation theme decorations (balloon arches, stage
                    drapes, banners)<br />
                    Custom-designed graduation backdrop with class year and
                    name<br />
                    Large floral centerpieces on each table, plus larger stage
                    floral arrangements<br />
                    Elegant lighting design (chandeliers, LED uplighting)<br />
                    Premium table settings (elegant plates, crystal glasses,
                    fancy napkins)<br />
                    Premium seating setup (comfortable chairs, high-end outdoor
                    seating)<br />
                    Custom photo booth setup with props and graduation-themed
                    decorations
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 400,000</div>
                    <div>Price for 20 Guests: UGX 800,000</div>
                    <div>Price for 50 Guests: UGX 2,000,000</div>
                    <div>Price for 100 Guests: UGX 4,000,000</div>
                    <div>Price for 200 Guests: UGX 8,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'standard1', '10', 400000)
                    "
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'standard1', '20', 800000)
                    "
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'standard1', '50', 2000000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'standard1', '100', 4000000)
                    "
                    >100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'standard1', '200', 8000000)
                    "
                    >200 Guests</a
                  >
                </div>
              </div>

              <!-- Standard 2 -->
              <div class="package-row">
                <div class="package-item standard" style="grid-column: 1 / -1">
                  <div class="package-name">B. Standard 2 (UGX 50,000)</div>
                  <div style="text-align: left; margin: 1rem 0">
                    <strong>Includes:</strong><br />
                    Exclusive graduation theme décor (grand balloon arches,
                    premium streamers, and stage backdrops)<br />
                    Luxury floral designs (grand arrangements, both for tables
                    and the stage)<br />
                    Premium LED chandeliers and spotlights for lighting<br />
                    High-end table settings (china, gold-plated utensils,
                    crystal glassware)<br />
                    Luxe seating arrangements (comfortable chairs or lounge
                    furniture for indoor and outdoor setups)<br />
                    Personalized photo booth with custom props, designed with
                    the class theme<br />
                    Customized backdrop with the graduate's name, class year,
                    and personal messages
                  </div>
                  <div
                    style="
                      display: grid;
                      grid-template-columns: repeat(
                        auto-fit,
                        minmax(150px, 1fr)
                      );
                      gap: 0.5rem;
                      margin: 1rem 0;
                    "
                  >
                    <div>Price for 10 Guests: UGX 500,000</div>
                    <div>Price for 20 Guests: UGX 1,000,000</div>
                    <div>Price for 50 Guests: UGX 2,500,000</div>
                    <div>Price for 100 Guests: UGX 5,000,000</div>
                    <div>Price for 200 Guests: UGX 10,000,000</div>
                  </div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'standard2', '10', 500000)
                    "
                    >10 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'standard2', '20', 1000000)
                    "
                    >20 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'standard2', '50', 2500000)
                    "
                    >50 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'standard2', '100', 5000000)
                    "
                    >100 Guests</a
                  >
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('graduation', 'standard2', '200', 10000000)
                    "
                    >200 Guests</a
                  >
                </div>
              </div>
            </div>

            <!-- Summary Table -->
            <div class="class-section">
              <div class="class-title">
                Summary of Graduation Party Pricing:
              </div>
              <div style="overflow-x: auto; margin: 1rem 0">
                <table
                  style="
                    width: 100%;
                    border-collapse: collapse;
                    font-size: 0.9rem;
                  "
                >
                  <thead>
                    <tr style="background: rgba(212, 175, 55, 0.1)">
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          text-align: left;
                        "
                      >
                        Package
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        10 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        20 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        50 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        100 Guests
                      </th>
                      <th
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        200 Guests
                      </th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 1 (UGX 30,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 300,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 600,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 3,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 6,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Basic 2 (UGX 40,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 400,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 800,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 4,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 8,000,000
                      </td>
                    </tr>
                    <tr>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Standard 1 (UGX 40,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 400,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 800,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 4,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 8,000,000
                      </td>
                    </tr>
                    <tr style="background: rgba(255, 255, 255, 0.02)">
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                          font-weight: bold;
                        "
                      >
                        Standard 2 (UGX 50,000/guest)
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 1,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 2,500,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 5,000,000
                      </td>
                      <td
                        style="
                          padding: 0.5rem;
                          border: 1px solid rgba(212, 175, 55, 0.2);
                        "
                      >
                        UGX 10,000,000
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>

            <!-- Package Breakdown -->
            <div class="class-section">
              <div class="class-title">Package Breakdown:</div>
              <div
                style="
                  padding: 1rem;
                  background: rgba(255, 255, 255, 0.02);
                  border-radius: 10px;
                "
              >
                <div style="margin-bottom: 1rem">
                  <strong>Decorations:</strong> Balloon arches, banners,
                  streamers, floral arrangements, custom backdrops.
                </div>
                <div style="margin-bottom: 1rem">
                  <strong>Seating:</strong> Comfortable seating (mats and
                  cushions for outdoor, chairs for indoor).
                </div>
                <div style="margin-bottom: 1rem">
                  <strong>Lighting:</strong> Simple LED or premium lighting
                  (chandeliers, uplighting).
                </div>
                <div>
                  <strong>Photo Booth:</strong> Graduation-themed props for a
                  memorable experience.
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Kuhingira Pricing -->
        <div class="event-pricing-card">
          <div class="event-header" onclick="togglePricing(this)">
            <div class="event-title">
              <span class="event-icon">🏡</span>
              Kuhingira
            </div>
            <span class="toggle-icon">▼</span>
          </div>
          <div class="pricing-details">
            <div class="class-section">
              <div class="class-title">Basic Class</div>
              <div class="package-row">
                <div class="package-item basic">
                  <div class="package-name">Basic</div>
                  <div class="package-price-display">UGX 1,000,000</div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('kuhingira', 'basic', 'basic', 1000000)
                    "
                    >Select</a
                  >
                </div>
                <div class="package-item standard">
                  <div class="package-name">Standard</div>
                  <div class="package-price-display">UGX 2,000,000</div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('kuhingira', 'basic', 'standard', 2000000)
                    "
                    >Select</a
                  >
                </div>
                <div class="package-item premium">
                  <div class="package-name">Premium</div>
                  <div class="package-price-display">UGX 4,000,000</div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('kuhingira', 'basic', 'premium', 4000000)
                    "
                    >Select</a
                  >
                </div>
              </div>
            </div>
            <div class="class-section">
              <div class="class-title">Middle Class</div>
              <div class="package-row">
                <div class="package-item basic">
                  <div class="package-name">Basic</div>
                  <div class="package-price-display">UGX 5,000,000</div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('kuhingira', 'middle', 'basic', 5000000)
                    "
                    >Select</a
                  >
                </div>
                <div class="package-item standard">
                  <div class="package-name">Standard</div>
                  <div class="package-price-display">UGX 10,000,000</div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('kuhingira', 'middle', 'standard', 10000000)
                    "
                    >Select</a
                  >
                </div>
                <div class="package-item premium">
                  <div class="package-name">Premium</div>
                  <div class="package-price-display">UGX 18,000,000</div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('kuhingira', 'middle', 'premium', 18000000)
                    "
                    >Select</a
                  >
                </div>
              </div>
            </div>
            <div class="class-section">
              <div class="class-title">First Class</div>
              <div class="package-row">
                <div class="package-item basic">
                  <div class="package-name">Basic</div>
                  <div class="package-price-display">UGX 22,000,000</div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('kuhingira', 'first', 'basic', 22000000)
                    "
                    >Select</a
                  >
                </div>
                <div class="package-item standard">
                  <div class="package-name">Standard</div>
                  <div class="package-price-display">UGX 28,000,000</div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('kuhingira', 'first', 'standard', 28000000)
                    "
                    >Select</a
                  >
                </div>
                <div class="package-item premium">
                  <div class="package-name">Premium</div>
                  <div class="package-price-display">UGX 30,000,000</div>
                  <a
                    href="#"
                    class="book-now-btn"
                    onclick="
                      bookPackage('kuhingira', 'first', 'premium', 30000000)
                    "
                    >Select</a
                  >
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- TENTS PAGE -->
    <div class="page tents-page" id="tents">
      <section class="services-hero">
        <h1>All Tent Types</h1>
        <p>
          Browse our full tent inventory, from intimate small tents to large
          event marquees and premium pavilion structures.
        </p>
      </section>

      <div class="about-text-side" style="padding: 2rem; max-width: 100%">
        <h2>Choose the right tent for your event</h2>
        <p>
          We provide tailored tent options for every scale of celebration,
          whether you need a cozy shelter for a small gathering or a grand
          marquee for hundreds of guests.
        </p>

        <div class="tents-grid">
          <div class="tent-card">
            <h3>Ordinary Tents</h3>
            <img
              src="https://i.ibb.co/HLJgnfSy/Simple-tent-styling-0758877828.jpg"
              alt="Simple tent styling"
              style="width: 100%; border-radius: 18px; margin: 1rem 0"
            />
            <div class="tent-size">Up to 30 guests</div>
            <p>
              Perfect for intimate ceremonies, product launches, and VIP dining.
              Compact footprint with elegant interior styling.
            </p>
          </div>
          <div class="tent-card">
            <h3>Pagora Tents</h3>
            <img
              src="https://i.ibb.co/xK64f24w/IMG-20250118-042642-932.jpg"
              alt="Pagora tent"
              style="width: 100%; border-radius: 18px; margin: 1rem 0"
            />
            <div class="tent-size">70 - 150 guests</div>
            <p>
              Ideal for birthday parties, seminars, and mid-sized weddings.
              Great for seating arrangements, lounge areas, and live
              entertainment.
            </p>
          </div>
          <div class="tent-card">
            <h3>Mulflex Tents</h3>
            <img
              src="https://i.ibb.co/whbdrtDp/Reception-tent.jpg"
              alt="Reception tent"
              style="width: 100%; border-radius: 18px; margin: 1rem 0"
            />
            <div class="tent-size">100 - 500 guests</div>
            <p>
              Designed for bigger celebrations, gala dinners, and corporate
              events. Strong structure with flexible décor and lighting options.
            </p>
          </div>
          <div class="tent-card">
            <h3>Mega Tents</h3>
            <img
              src="https://i.ibb.co/wZBVDkm8/20260531-094416.jpg"
              alt="Mega tent"
              style="width: 100%; border-radius: 18px; margin: 1rem 0"
            />
            <img
              src="https://i.ibb.co/h1sVp4kB/20260531-094015.jpg"
              alt="Mega tent"
              style="width: 100%; border-radius: 18px; margin: 1rem 0"
            />
            <div class="tent-size">500 - 5000 guests</div>
            <p>
              For large weddings, conferences, and festival-style events. Custom
              layouts, stage-ready setups, and premium finishes.
            </p>
          </div>
        </div>

        <p style="margin-top: 2rem">
          Need a custom tent layout?
          <a href="#" onclick="showPage('book', event)">Book your event</a> and
          our team will design the perfect tent plan.
        </p>
      </div>
    </div>

    <!-- EVENT TYPES PAGE -->
    <div class="page event-types-page" id="eventTypes">
      <section class="services-hero">
        <h1>Types of Events in Uganda</h1>
        <p>
          Explore the most important event categories celebrated across Uganda,
          with examples of ceremonies, festivals, and cultural gatherings.
        </p>
        <p style="font-weight: 600; margin-top: 1rem">
          We decorate all types of events, from traditional ceremonies to
          corporate functions, festivals, religious gatherings, sports events,
          and lifestyle celebrations.
        </p>
      </section>

      <div class="about-text-side" style="padding: 2rem; max-width: 100%">
        <h2>🇺🇬 1. Cultural & Traditional Events</h2>
        <p>These celebrate Uganda’s many ethnic groups and kingdoms.</p>
        <ul>
          <li>
            Imbalu Circumcision Ceremony – initiation ritual among the Bagisu
          </li>
          <li>Empango Ceremony – marks the Omukama’s reign</li>
          <li>Ekyooto Ha Mpango – revival of Tooro traditions</li>
          <li>Buganda Royal Events – e.g., Kabaka’s birthday run</li>
        </ul>
        <p><strong>What we do:</strong></p>
        <ul>
          <li>
            Traditional décor styling with cultural fabrics and royal accents
          </li>
          <li>
            Stage backdrops, ceremonial seating, and heritage table settings
          </li>
          <li>
            Traditional floral arrangements and lighting for cultural stages
          </li>
        </ul>

        <h2>🎶 2. Music & Arts Festivals</h2>
        <p>Uganda has a growing creative scene.</p>
        <ul>
          <li>Nyege Nyege Festival – internationally known music festival</li>
          <li>Bayimba International Festival – music, dance, theater</li>
          <li>Blankets and Wine Uganda – lifestyle + live music</li>
          <li>Kampala Art Biennale – visual arts showcase</li>
        </ul>
        <p><strong>What we do:</strong></p>
        <ul>
          <li>Festival entrances, stage décor, and branded lounge areas</li>
          <li>Artist green room styling, photo walls, and lighting effects</li>
          <li>
            Art display spaces, chill-out zones, and social media-ready décor
          </li>
        </ul>

        <h2>🙏 3. Religious Events</h2>
        <p>
          Uganda is deeply religious, with major Christian and Muslim
          gatherings.
        </p>
        <ul>
          <li>Uganda Martyrs Day – huge pilgrimage to Namugongo</li>
          <li>Eid al-Fitr – marks end of Ramadan</li>
          <li>Eid al-Adha</li>
          <li>Christmas and Easter celebrations</li>
          <li>
            Baptism and christening ceremonies – church blessings and family
            reception décor
          </li>
          <li>Kuhinira – traditional welcome-home celebration for newborns</li>
        </ul>
        <p><strong>What we do:</strong></p>
        <ul>
          <li>Respectful church and mosque décor with elegant draping</li>
          <li>Altar/ stage styling, seating plans, and ceremonial lighting</li>
          <li>
            Seasonal accents and floral arrangements for worship gatherings
          </li>
          <li>
            Baptism and baby naming décor with soft florals, candles, and
            dedication tables
          </li>
          <li>
            Kuhinira styling with traditional fabrics, ceremonial tables, and
            welcome-home displays
          </li>
        </ul>

        <h2>🏛️ 4. National & Political Events</h2>
        <p>Important for patriotism and governance.</p>
        <ul>
          <li>Independence Day Uganda</li>
          <li>Liberation Day Uganda</li>
          <li>Uganda General Elections</li>
          <li>State of the Nation Address Uganda</li>
        </ul>
        <p><strong>What we do:</strong></p>
        <ul>
          <li>Patriotic stage décor, flags, and ceremonial furniture</li>
          <li>VIP seating, podium styling, and official event signage</li>
          <li>Lighting and audio-friendly décor for large public gatherings</li>
        </ul>

        <h2>🏃 5. Sports Events</h2>
        <p>From marathons to international competitions.</p>
        <ul>
          <li>Kampala Marathon</li>
          <li>Uganda Cup</li>
          <li>CECAFA Cup</li>
          <li>Local football matches (e.g., Uganda Cranes games)</li>
        </ul>
        <p><strong>What we do:</strong></p>
        <ul>
          <li>Entrance arches, finish line décor, and fan zones</li>
          <li>Team branding, VIP lounges, and sponsor displays</li>
          <li>Sports-themed lighting and stage settings for ceremonies</li>
        </ul>

        <h2>💼 6. Business & Trade Events</h2>
        <p>Focused on networking, innovation, and commerce.</p>
        <ul>
          <li>Uganda International Trade Fair</li>
          <li>Harvest Money Expo</li>
          <li>ICT Innovation Week Uganda</li>
        </ul>
        <p><strong>What we do:</strong></p>
        <ul>
          <li>Exhibition booths, branded displays, and corporate lounges</li>
          <li>
            Stage décor for presentations, panel discussions, and product demos
          </li>
          <li>
            Networking spaces, lighting, and signage for polished business
            events
          </li>
        </ul>

        <h2>🎓 7. Educational & Academic Events</h2>
        <p>Held by schools, universities, and institutions.</p>
        <ul>
          <li>Graduation ceremonies (e.g., Makerere University graduations)</li>
          <li>Academic conferences and research symposiums</li>
          <li>Career fairs and student exhibitions</li>
        </ul>
        <p><strong>What we do:</strong></p>
        <ul>
          <li>Stage décor, lecterns, and backdrop design for ceremonies</li>
          <li>Exhibition spaces, branded visuals, and presentation zones</li>
          <li>
            Graduate photo walls, seating layouts, and ceremonial lighting
          </li>
        </ul>

        <h2>🎉 8. Social & Lifestyle Events</h2>
        <p>Modern urban lifestyle events.</p>
        <ul>
          <li>Fashion shows (e.g., Abryanz Style and Fashion Awards)</li>
          <li>Comedy shows (e.g., Comedy Store Uganda)</li>
          <li>Nightlife events, parties, and themed hangouts</li>
        </ul>
        <p><strong>What we do:</strong></p>
        <ul>
          <li>Runway décor, stage styling, and lounge areas</li>
          <li>Theme-based lighting, bar styling, and VIP seating</li>
          <li>Social media-ready backdrops, signage, and event props</li>
        </ul>

        <h2>🌍 9. Tourism & Wildlife Events</h2>
        <p>Promote Uganda as a travel destination.</p>
        <ul>
          <li>Pearl of Africa Tourism Expo</li>
          <li>Gorilla naming or conservation awareness events</li>
          <li>National park festivals and travel expos</li>
        </ul>
        <p><strong>What we do:</strong></p>
        <ul>
          <li>Destination-themed décor, expo booths, and immersive displays</li>
          <li>Photo zones, cultural motifs, and wildlife-inspired design</li>
          <li>Lighting and signage that highlight tourism attractions</li>
        </ul>

        <h2>🎬 10. Film & Media Events</h2>
        <p>Growing film industry in Uganda.</p>
        <ul>
          <li>Uganda Film Festival</li>
          <li>Amakula International Film Festival</li>
        </ul>
        <p><strong>What we do:</strong></p>
        <ul>
          <li>Red carpet décor, screening lounges, and sponsor branding</li>
          <li>Stage styling for awards, panels, and press conferences</li>
          <li>Media-friendly backdrops, lighting, and hospitality spaces</li>
        </ul>

        <h3>Summary</h3>
        <p>
          In Uganda, events generally fall into these 10 major categories:
          Cultural & traditional, Music & arts, Religious, National & political,
          Sports, Business & trade, Educational, Social & lifestyle, Tourism,
          Film & media.
        </p>
      </div>
    </div>

    <!-- OTHER EVENTS PAGE -->
    <div class="page event-types-page" id="otherEvents">
      <section class="services-hero">
        <h1>Other Event Types</h1>
        <p>
          Discover more event categories we expertly style, with Ugandan pricing
          and service details for each celebration.
        </p>
      </section>

      <div class="services-grid-with-prices">
        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">🎉</div>
            <h3>Anniversary Celebrations</h3>
          </div>
          <div class="service-price-body">
            <p>
              Romantic décor, bespoke table settings, centerpiece designs, mood
              lighting, and special touches for memorable anniversaries.
            </p>
            <div class="starting-price">
              <div class="starting-price-label">Price Range</div>
              <div class="starting-price-amount">UGX 1,500,000 – 8,000,000</div>
            </div>
          </div>
        </div>

        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">💼</div>
            <h3>Corporate Events</h3>
          </div>
          <div class="service-price-body">
            <p>
              Professional event décor for conferences, seminars, product
              launches, and company celebrations with a polished corporate look.
            </p>
            <div class="starting-price">
              <div class="starting-price-label">Price Range</div>
              <div class="starting-price-amount">
                UGX 2,000,000 – 15,000,000
              </div>
            </div>
          </div>
        </div>

        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">🎬</div>
            <h3>Product Launches</h3>
          </div>
          <div class="service-price-body">
            <p>
              Elegant launch styling, stage décor, branding displays, ambient
              lighting, and guest reception décor for high-impact product
              reveals.
            </p>
            <div class="starting-price">
              <div class="starting-price-label">Price Range</div>
              <div class="starting-price-amount">
                UGX 3,000,000 – 20,000,000
              </div>
            </div>
          </div>
        </div>

        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">👶</div>
            <h3>Baby Naming & Christening</h3>
          </div>
          <div class="service-price-body">
            <p>
              Soft, welcoming décor for baby naming ceremonies with gentle
              florals, pastel accents, and elegant seating arrangements.
            </p>
            <div class="starting-price">
              <div class="starting-price-label">Price Range</div>
              <div class="starting-price-amount">UGX 400,000 – 4,000,000</div>
            </div>
          </div>
        </div>

        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">🏆</div>
            <h3>Award Ceremonies</h3>
          </div>
          <div class="service-price-body">
            <p>
              Premium stage décor, red carpet styling, elegant seating, and
              branded visuals for award nights and gala events.
            </p>
            <div class="starting-price">
              <div class="starting-price-label">Price Range</div>
              <div class="starting-price-amount">
                UGX 2,500,000 – 18,000,000
              </div>
            </div>
          </div>
        </div>

        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">🎤</div>
            <h3>Concerts & Entertainment</h3>
          </div>
          <div class="service-price-body">
            <p>
              Bold stage décor, feature lighting, audience styling, and
              immersive décor for live performances and entertainment events.
            </p>
            <div class="starting-price">
              <div class="starting-price-label">Price Range</div>
              <div class="starting-price-amount">
                UGX 3,000,000 – 25,000,000
              </div>
            </div>
          </div>
        </div>

        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">👪</div>
            <h3>Family Reunions</h3>
          </div>
          <div class="service-price-body">
            <p>
              Warm family-focused décor, seating lounges, dining areas, and
              gathering spaces designed to bring everyone together comfortably.
            </p>
            <div class="starting-price">
              <div class="starting-price-label">Price Range</div>
              <div class="starting-price-amount">UGX 600,000 – 8,000,000</div>
            </div>
          </div>
        </div>

        <div class="service-price-card">
          <div class="service-price-header">
            <div class="service-price-icon">🎄</div>
            <h3>Holiday & Seasonal Events</h3>
          </div>
          <div class="service-price-body">
            <p>
              Festive décor, themed lighting, table styling, and seasonal
              accents for Christmas, New Year, and holiday celebrations.
            </p>
            <div class="starting-price">
              <div class="starting-price-label">Price Range</div>
              <div class="starting-price-amount">UGX 700,000 – 12,000,000</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ACCESSORIES PAGE -->
    <div class="page accessories-page" id="accessories">
      <section class="services-hero">
        <h1>Decoration Accessories</h1>
        <p>
          Discover our full range of decoration accessories designed to elevate
          your event styling.
        </p>
      </section>
      <div class="about-text-side" style="padding: 2rem; max-width: 100%">
        <h2>LIGHTING</h2>
        <p>
          We provide ambient lighting, uplighting, fairy lights, chandeliers,
          lanterns, and LED décor to create atmosphere and drama.
        </p>
        <img
          src="https://i.ibb.co/Q3BFDBgD/de51058c73fc8fde3d0b98bd1b1f57f8.jpg"
          alt="Lighting display"
          style="width: 100%; border-radius: 18px; margin: 1.5rem 0"
        />
        <img
          src="https://i.ibb.co/QF6CC7bZ/5b421bc76115531d3eefbc56ade92917.jpg"
          alt="Lighting accent"
          style="width: 100%; border-radius: 18px; margin: 1.5rem 0"
        />
        <ul>
          <li>
            String lights, fairy lights, curtain lights, and lantern displays
          </li>
          <li>LED uplights for walls, stages, and marquees</li>
          <li>Chandeliers, pendants, and hanging lantern installations</li>
          <li>
            Spotlights, coloured lighting effects, and mood lighting accents
          </li>
          <li>
            Table lamps, pathway lighting, and decorative outdoor lighting
          </li>
        </ul>
        <h2>TABLE SETUP</h2>
        <p>
          Elegant tablescapes with linens, runners, chargers, napkins,
          centrepieces, place cards, cutlery styling, and table accessories.
        </p>
        <img
          src="https://i.ibb.co/wZHYnjnV/4c58dc214c40bffba235f55040867d9a.jpg"
          alt="Table setup"
          style="width: 100%; border-radius: 18px; margin: 1.5rem 0"
        />
        <img
          src="https://i.ibb.co/QFfkp4nW/86a04b91ebc4b94d75527f13f6f5ec65.jpg"
          alt="Table setup detail"
          style="width: 100%; border-radius: 18px; margin: 1.5rem 0"
        />
        <ul>
          <li>
            Tablecloths, runners, overlays, and customised colour palettes
          </li>
          <li>Chair covers, sashes, cushions, and seating enhancements</li>
          <li>
            Chargers, plates, glassware, cutlery styling, and napkin folds
          </li>
          <li>
            Floral centrepieces, candles, vases, lanterns, and table accents
          </li>
          <li>
            Place cards, menus, signage, cake table décor, and buffet styling
          </li>
        </ul>
        <h2>CEILING TREATMENT & TRUSSING</h2>
        <p>
          Suspended décor, draping, rigging, truss structures, hanging florals,
          and decorative ceiling installations.
        </p>
        <ul>
          <li>Fabric drapes, swags, clouds, and ceiling linens</li>
          <li>Truss frames for lighting, signage, and hanging décor</li>
          <li>Suspended greenery, florals, chandeliers, and installations</li>
          <li>Ceiling grids, rigging points, and structural support systems</li>
          <li>Backlit ceiling features and decorative overhead designs</li>
        </ul>
        <h2>TENT DECORATION</h2>
        <p>
          Complete tent styling, fabric draping, chandelier installation, tent
          liners, and decorative tent interiors.
        </p>
        <ul>
          <li>
            Tent liners, sidewalls, clear roofs, and full marquee dressing
          </li>
          <li>Fabric swags, ceiling treatment, pole covers, and drapery</li>
          <li>Chandeliers, lanterns, and tent lighting packages</li>
          <li>
            Entrance décor, stage dressing, and lounge styling inside tents
          </li>
          <li>
            Wedding canopies, banquet seating, and decorative tent interiors
          </li>
        </ul>
        <h2>FLOOR DRESSING AND BOARD WORK</h2>
        <p>
          Stylish floor coverings, dancefloor design, runway board work, stage
          flooring, and elevated event surfaces.
        </p>
        <ul>
          <li>
            Dancefloors, runway floors, stage platforms, and platform covering
          </li>
          <li>Carpets, runners, patterned flooring, and branded walkways</li>
          <li>Board work for stages, podiums, lounges, and feature areas</li>
          <li>
            Custom floor decals, gloss finishes, mirrored surfaces, and marquees
          </li>
          <li>Entrance flooring, welcome mats, and VIP zone dressing</li>
        </ul>
        <h2>WALKWAY & AISLE ACCESSORIES</h2>
        <p>
          Defined walkways and aisles with stylish accessories for event entry
          points, red carpet treatments, and guest pathways.
        </p>
        <ul>
          <li>Carpet runners, aisle runners, and red carpet installations</li>
          <li>Edge lighting, lanterns, fairy lights, and pathway candles</li>
          <li>
            Flower petals, aisle florals, palm leaves, and greenery borders
          </li>
          <li>Stanchions, velvet ropes, arches, and entrance frames</li>
          <li>Directional signs, branded floor graphics, and welcome decals</li>
        </ul>
        <h2>HIGHTABLE SETUP AND BACKDROP</h2>
        <p>
          High table décor with floral accents, luxe table styling, feature
          backdrops, media walls, and branded event panels.
        </p>
        <img
          src="https://i.ibb.co/4gXtxkkR/98da29ec5191c32da7565b78e85f32f9.jpg"
          alt="High table setup and backdrop"
          style="width: 100%; border-radius: 18px; margin: 1.5rem 0"
        />
        <ul>
          <li>
            High cocktail tables with linen, runners, centrepieces, and styling
          </li>
          <li>
            Backdrop walls, branded panels, floral walls, and media boards
          </li>
          <li>
            Photo walls, step-and-repeat banners, and press interview areas
          </li>
          <li>VIP lounge backdrops, sponsor walls, and signage displays</li>
          <li>
            Floral arches, fabric frames, and illuminated backdrop features
          </li>
        </ul>
        <h2>PHOTOBOOTH</h2>
        <p>
          Custom photo booth styling with themed backdrops, props, lighting, and
          branded photo areas for memorable event captures.
        </p>
        <ul>
          <li>
            Backdrop styling for selfies, group photos, and branded photos
          </li>
          <li>Themed props, frames, signage, and brandable décor</li>
          <li>Portable booth panels, ring lights, and photo station styling</li>
          <li>Selfie stations, mirror booths, and interactive photo zones</li>
          <li>
            Props storage, setup coordination, and guest photo area styling
          </li>
        </ul>
      </div>
    </div>

    <!-- BOOK PAGE -->
    <div class="page book-page" id="book">
      <div class="book-header">
        <div class="section-decoration">❋ ✦ ❋</div>
        <h1>Book Your Event</h1>
        <p>
          Fill in the details below and we'll create magic for your special day
        </p>
        <div class="section-decoration">✦ ❋ ✦</div>
        <a href="#" class="hero-cta" onclick="showPage('questionnaire', event)">
          Event Questionnaire →
        </a>
      </div>

      <div class="booking-container">
        <div class="form-progress">
          <div class="progress-step active">
            <div class="step-circle">1</div>
            <span class="step-label">Details</span>
          </div>
          <div class="progress-step">
            <div class="step-circle">2</div>
            <span class="step-label">Theme</span>
          </div>
          <div class="progress-step">
            <div class="step-circle">3</div>
            <span class="step-label">Package</span>
          </div>
          <div class="progress-step">
            <div class="step-circle">4</div>
            <span class="step-label">Confirm</span>
          </div>
        </div>

        <form id="bookingForm">
          <div class="form-grid">
            <div class="form-group">
              <label>Full Name *</label>
              <input
                type="text"
                name="fullname"
                required
                placeholder="Your full name"
              />
            </div>
            <div class="form-group">
              <label>Phone Number *</label>
              <input
                type="tel"
                name="phone"
                required
                placeholder="07XX XXX XXX"
              />
            </div>
            <div class="form-group">
              <label>Email Address *</label>
              <input
                type="email"
                name="email"
                required
                placeholder="your@email.com"
              />
            </div>
            <div class="form-group">
              <label>Event Type *</label>
              <select
                name="eventType"
                id="eventTypeSelect"
                required
                onchange="
                  updatePackages();
                  updateServiceCosts();
                "
              >
                <option value="">Select Event Type</option>
                <option value="wedding">Wedding</option>
                <option value="introduction">Introduction (Kwanjula)</option>
                <option value="kukyala">Kukyala</option>
                <option value="birthday">Birthday Party</option>
                <option value="bridal-shower">Bridal Shower</option>
                <option value="baby-shower">Baby Shower</option>
                <option value="kuhingira">Kuhingira</option>
                <option value="other">Other</option>
              </select>
            </div>

            <div class="form-group">
              <label>Preferred Color</label>
              <div class="color-wheel-section">
                <input
                  type="color"
                  id="themeColor"
                  name="themeColor"
                  value="#2baf76"
                />
                <div class="color-selection-meta">
                  <span>Pick the main theme color</span>
                  <span id="selectedColorValue">#2baf76</span>
                </div>
              </div>
            </div>

            <div class="form-group">
              <label>Accent Color</label>
              <div class="color-wheel-section">
                <input
                  type="color"
                  id="accentColor"
                  name="accentColor"
                  value="#b7f2d2"
                />
                <div class="color-selection-meta">
                  <span>Pick an accent or highlight color</span>
                  <span id="selectedAccentValue">#b7f2d2</span>
                </div>
              </div>
            </div>

            <!-- Package Selection with Visible Prices -->
            <div
              class="package-section"
              id="packageSection"
              style="display: none"
            >
              <div class="package-tabs">
                <button
                  type="button"
                  class="package-tab active"
                  onclick="setPackageClass('basic', event)"
                >
                  Basic Class
                </button>
                <button
                  type="button"
                  class="package-tab"
                  onclick="setPackageClass('middle', event)"
                >
                  Middle Class
                </button>
                <button
                  type="button"
                  class="package-tab"
                  onclick="setPackageClass('first', event)"
                >
                  First Class
                </button>
              </div>
              <div class="package-cards" id="packageCards">
                <!-- Populated by JS with prices -->
              </div>
              <div
                class="form-group full-width"
                id="packageEstimateContainer"
                style="display: none"
              >
                <div id="packageEstimate" class="package-estimate">
                  Estimated Total: UGX 0
                </div>
                <small
                  style="color: rgba(255, 255, 255, 0.6); font-size: 0.85rem"
                >
                  Select a wedding or introduction package, then enter guest
                  numbers.
                </small>
              </div>
              <input
                type="hidden"
                name="selectedClass"
                id="selectedClass"
                value="basic"
              />
              <input
                type="hidden"
                name="selectedPackage"
                id="selectedPackage"
              />
              <input type="hidden" name="packagePrice" id="packagePrice" />
              <input
                type="hidden"
                name="selectedServicesList"
                id="selectedServicesList"
              />
              <input
                type="hidden"
                name="serviceCostTotal"
                id="serviceCostTotal"
                value="0"
              />
              <input
                type="hidden"
                name="transportCostTotal"
                id="transportCostTotal"
                value="0"
              />
              <input
                type="hidden"
                name="venueDistance"
                id="venueDistance"
                value=""
              />
            </div>

            <div class="form-group">
              <label>Event Date *</label>
              <input type="date" name="eventDate" required />
            </div>
            <div class="form-group">
              <label>Event Time *</label>
              <input type="time" name="eventTime" required />
            </div>
            <div class="form-group">
              <label>Venue Type *</label>
              <select name="venueType" required>
                <option value="">Select Venue Type</option>
                <option value="garden">Garden/Outdoor</option>
                <option value="hall">Reception Hall</option>
                <option value="hotel">Hotel Bedroom</option>
                <option value="home">Private Residence</option>
                <option value="other">Other</option>
              </select>
            </div>
            <div class="form-group">
              <label>Number of Guests *</label>
              <input
                type="number"
                id="guestCount"
                name="guestCount"
                min="50"
                max="2000"
                required
                placeholder="Enter guests (50 - 2000)"
                oninput="
                  updatePackages();
                  updateServiceCosts();
                "
              />
              <small
                style="color: rgba(255, 255, 255, 0.6); font-size: 0.85rem"
              >
                Adjust guest count to see automatic price updates for wedding
                packages.
              </small>
            </div>
            <!-- VENUE DETAILS SECTION -->
            <div
              class="form-group full-width"
              style="grid-column: 1 / -1; margin-top: 1rem"
            >
              <div
                style="
                  background: linear-gradient(
                    135deg,
                    rgba(212, 175, 55, 0.1),
                    rgba(171, 131, 58, 0.05)
                  );
                  border: 2px solid rgba(212, 175, 55, 0.3);
                  border-radius: 15px;
                  padding: 2rem;
                  margin-bottom: 1rem;
                "
              >
                <h4
                  style="
                    color: var(--emerald);
                    font-family: &quot;Playfair Display&quot;, serif;
                    margin-bottom: 1.5rem;
                    font-size: 1.3rem;
                    text-align: center;
                  "
                >
                  🏛️ Venue Details
                </h4>

                <div
                  class="form-grid"
                  style="
                    display: grid;
                    grid-template-columns: 1fr 1fr;
                    gap: 1.5rem;
                  "
                >
                  <div class="form-group" style="grid-column: 1 / -1">
                    <label>Venue Name *</label>
                    <input
                      type="text"
                      name="venueName"
                      required
                      placeholder="Enter venue name (e.g., Serena Hotel, Kampala)"
                    />
                  </div>

                  <div class="form-group">
                    <label>District *</label>
                    <input
                      type="text"
                      name="district"
                      required
                      placeholder="Enter district (e.g., Kampala, Wakiso, Mukono)"
                    />
                  </div>

                  <div class="form-group">
                    <label>City/Area *</label>
                    <input
                      type="text"
                      name="cityArea"
                      required
                      placeholder="Enter city or area"
                    />
                  </div>

                  <div class="form-group" style="grid-column: 1 / -1">
                    <label>Full Address with Landmarks *</label>
                    <textarea
                      name="fullAddress"
                      rows="3"
                      required
                      placeholder="Enter complete address with nearby landmarks, directions, or notable buildings for easy location..."
                    ></textarea>
                  </div>

                  <div class="form-group" style="grid-column: 1 / -1">
                    <label>Distance from Equatorial Mall (km)</label>
                    <input
                      type="text"
                      name="venueDistance"
                      placeholder="Enter estimated distance (e.g., 5 km, 12 km)"
                    />
                    <small
                      style="
                        color: rgba(255, 255, 255, 0.6);
                        font-size: 0.85rem;
                      "
                    >
                      Enter the main venue address and we’ll calculate the
                      driving distance from Equatorial Mall, Kampala.
                    </small>
                  </div>

                  <div class="form-group">
                    <label>Contact Person at Venue *</label>
                    <input
                      type="text"
                      name="venueContactPerson"
                      required
                      placeholder="Name of person managing the venue"
                    />
                  </div>

                  <div class="form-group">
                    <label>Venue Contact Number *</label>
                    <input
                      type="tel"
                      name="venueContactPhone"
                      required
                      placeholder="Phone number of venue contact"
                    />
                  </div>

                  <div class="form-group" style="grid-column: 1 / -1">
                    <label>Venue Alternative Contact (Optional)</label>
                    <input
                      type="text"
                      name="venueAltContact"
                      placeholder="Alternative phone or email for venue"
                    />
                  </div>
                </div>
              </div>
            </div>
            <div class="form-group full-width">
              <label>Tell us exactly what you want</label>
              <textarea
                name="clientWish"
                rows="4"
                placeholder="Describe what you want, your preferred style, and special requests..."
              ></textarea>
            </div>
            <div class="form-group full-width">
              <label>Additional Details</label>
              <textarea
                name="details"
                rows="4"
                placeholder="Tell us more about your vision, specific requirements, or special requests..."
              ></textarea>
            </div>
          </div>

          <div
            style="
              display: flex;
              gap: 1rem;
              margin-top: 1.5rem;
              flex-wrap: wrap;
            "
          >
            <button
              type="button"
              class="submit-btn"
              onclick="submitBookingBySms(event)"
            >
              Send by SMS
            </button>
            <button
              type="button"
              class="submit-btn"
              onclick="submitBookingByWhatsApp(event)"
            >
              Send by WhatsApp
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- QUESTIONNAIRE PAGE -->
    <div class="page questionnaire-page" id="questionnaire">
      <div class="book-header">
        <div class="section-decoration">❋ ✦ ❋</div>
        <h1>Event Planning Questionnaire</h1>
        <p>
          Answer these quick questions so we can design your event décor with
          precision and personality.
        </p>
        <div class="section-decoration">✦ ❋ ✦</div>
      </div>
      <div class="booking-container">
        <form id="questionnaireForm">
          <div class="form-grid">
            <div class="form-group">
              <label>Full Name *</label>
              <input
                type="text"
                name="clientName"
                required
                placeholder="Your full name"
              />
            </div>
            <div class="form-group">
              <label>Phone Number *</label>
              <input
                type="tel"
                name="clientPhone"
                required
                placeholder="07XX XXX XXX"
              />
            </div>
            <div class="form-group">
              <label>Email Address *</label>
              <input
                type="email"
                name="clientEmail"
                required
                placeholder="your@email.com"
              />
            </div>
            <div class="form-group">
              <label>Event Type *</label>
              <select name="eventTypeQ" required>
                <option value="">Select Event Type</option>
                <option value="Wedding">Wedding</option>
                <option value="Introduction (Kwanjula)">
                  Introduction (Kwanjula)
                </option>
                <option value="Kukyala">Kukyala</option>
                <option value="Birthday Party">Birthday Party</option>
                <option value="Bridal Shower">Bridal Shower</option>
                <option value="Baby Shower">Baby Shower</option>
                <option value="Kuhingira">Kuhingira</option>
                <option value="Corporate Event">Corporate Event</option>
                <option value="Anniversary">Anniversary</option>
                <option value="Other">Other</option>
              </select>
            </div>
            <div class="form-group">
              <label>Event Date *</label>
              <input type="date" name="eventDateQ" required />
            </div>
            <div class="form-group">
              <label>Event Time *</label>
              <input type="time" name="eventTimeQ" required />
            </div>
            <div class="form-group">
              <label>Venue Name *</label>
              <input
                type="text"
                name="venueNameQ"
                required
                placeholder="Venue name"
              />
            </div>
            <div class="form-group">
              <label>District / Area *</label>
              <input
                type="text"
                name="venueAreaQ"
                required
                placeholder="District, city or area"
              />
            </div>
            <div class="form-group">
              <label>Estimated Guest Count *</label>
              <input
                type="number"
                name="guestCountQ"
                min="1"
                required
                placeholder="Expected guests"
              />
            </div>
            <div class="form-group">
              <label>Estimated Budget *</label>
              <input
                type="text"
                name="budgetRange"
                placeholder="Enter your budget estimate"
              />
            </div>
            <div class="form-group full-width">
              <label>Preferred Theme / Style *</label>
              <textarea
                name="themeStyle"
                rows="3"
                required
                placeholder="Describe the style or mood you want"
              ></textarea>
            </div>
            <div class="form-group full-width">
              <label>Preferred Colors *</label>
              <textarea
                name="preferredColors"
                rows="2"
                required
                placeholder="List your main colors or color palette"
              ></textarea>
            </div>
            <div class="form-group full-width">
              <label>Main Focus of the Event *</label>
              <textarea
                name="eventFocus"
                rows="2"
                required
                placeholder="What should feel most special about this event?"
              ></textarea>
            </div>
            <div class="form-group full-width">
              <label>Key Elements You Want *</label>
              <textarea
                name="keyElements"
                rows="2"
                required
                placeholder="Example: flowers, lighting, draping, photo area"
              ></textarea>
            </div>
            <div class="form-group full-width">
              <label>Floral Preference</label>
              <textarea
                name="floralPreference"
                rows="2"
                placeholder="Tell us if you prefer roses, orchids, seasonal flowers, etc."
              ></textarea>
            </div>
            <div class="form-group full-width">
              <label>Lighting / Ambience</label>
              <textarea
                name="lightingPreference"
                rows="2"
                placeholder="Warm glow, dramatic uplighting, chandeliers, fairy lights, etc."
              ></textarea>
            </div>
            <div class="form-group full-width">
              <label>Audio / Entertainment Needs</label>
              <textarea
                name="audioNeeds"
                rows="2"
                placeholder="Sound, DJ, live band, speakers, stage, etc."
              ></textarea>
            </div>
            <div class="form-group full-width">
              <label>Venue Setup Time *</label>
              <input
                type="text"
                name="setupTime"
                required
                placeholder="Preferred setup or arrival time"
              />
            </div>
            <div class="form-group full-width">
              <label>Guest Arrival Time *</label>
              <input
                type="text"
                name="arrivalTime"
                required
                placeholder="Estimated guest arrival time"
              />
            </div>
            <div class="form-group full-width">
              <label>Special Traditions / Customs</label>
              <textarea
                name="traditions"
                rows="2"
                placeholder="Any cultural or family traditions to include?"
              ></textarea>
            </div>
            <div class="form-group full-width">
              <label>Any Special Requests</label>
              <textarea
                name="specialRequests"
                rows="3"
                placeholder="Tell us about anything extra you want or need"
              ></textarea>
            </div>
            <div class="form-group full-width">
              <label>Additional Notes / Questions</label>
              <textarea
                name="extraNotes"
                rows="4"
                placeholder="Any other information or questions for our team"
              ></textarea>
            </div>
          </div>
          <div
            style="
              display: flex;
              gap: 1rem;
              margin-top: 1.5rem;
              flex-wrap: wrap;
            "
          >
            <button
              type="button"
              class="submit-btn"
              onclick="submitQuestionnaireBySms(event)"
            >
              Send Questionnaire by SMS
            </button>
            <button
              type="button"
              class="submit-btn"
              onclick="submitQuestionnaireByWhatsApp(event)"
            >
              Send Questionnaire by WhatsApp
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- LOCATIONS PAGE -->
    <div class="page locations-page" id="locations">
      <div class="book-header">
        <div class="section-decoration">❋ ✦ ❋</div>
        <h1>Uganda Cities & Villages</h1>
        <p>
          We deliver décor and event styling across Uganda, from cities to
          villages in every region.
        </p>
        <div class="section-decoration">✦ ❋ ✦</div>
      </div>
      <div class="booking-container">
        <div class="section-header">
          <h2>Our Service Areas</h2>
          <p>
            Whether you are in Kampala Metro, major cities or remote villages,
            our decoration team reaches every corner of Uganda.
          </p>
        </div>
        <div class="location-grid">
          <div>
            <h3>Kampala Metro</h3>
            <ul>
              <li>Kampala</li>
              <li>Wakiso</li>
              <li>Kira</li>
              <li>Nansana</li>
              <li>Makindye</li>
              <li>Kasangati</li>
              <li>Gayaza</li>
              <li>Entebbe</li>
              <li>Mukono</li>
              <li>Lugazi</li>
            </ul>
          </div>
          <div>
            <h3>Central & Southern</h3>
            <ul>
              <li>Mpigi</li>
              <li>Masaka</li>
              <li>Kayunga</li>
              <li>Buikwe</li>
              <li>Mityana</li>
              <li>Sembabule</li>
              <li>Kalungu</li>
              <li>Kalangala</li>
              <li>Lyantonde</li>
              <li>Rakai</li>
            </ul>
          </div>
          <div>
            <h3>Western Region</h3>
            <ul>
              <li>Mbarara</li>
              <li>Fort Portal</li>
              <li>Hoima</li>
              <li>Kabale</li>
              <li>Kasese</li>
              <li>Kyenjojo</li>
              <li>Bushenyi</li>
              <li>Rukungiri</li>
              <li>Ntungamo</li>
              <li>Kisoro</li>
            </ul>
          </div>
          <div>
            <h3>Eastern Region</h3>
            <ul>
              <li>Jinja</li>
              <li>Mbale</li>
              <li>Soroti</li>
              <li>Iganga</li>
              <li>Tororo</li>
              <li>Busia</li>
              <li>Pallisa</li>
              <li>Kamuli</li>
              <li>Bugiri</li>
              <li>Budaka</li>
            </ul>
          </div>
          <div>
            <h3>Northern Region</h3>
            <ul>
              <li>Gulu</li>
              <li>Lira</li>
              <li>Arua</li>
              <li>Kitgum</li>
              <li>Nebbi</li>
              <li>Moroto</li>
              <li>Masindi</li>
              <li>Pakwach</li>
              <li>Kalongo</li>
              <li>Apac</li>
            </ul>
          </div>
        </div>
        <p style="color: rgba(255, 255, 255, 0.7); margin-top: 1.5rem">
          We also cover hundreds of smaller towns and villages across Uganda's
          districts. If your location is not listed, contact us and we will be
          there.
        </p>
      </div>
    </div>

    <!-- ACCOUNT PAGE -->
    <div class="page myAccount-page" id="myAccount">
      <div class="account-header">
        <div class="section-decoration">✦ ❋ ✦</div>
        <h1>Create Account With Us</h1>
        <p>
          Register with Bridal Concepts Uganda to save your event details, track
          your booking, and receive personalized décor recommendations.
        </p>
        <div class="section-decoration">❋ ✦ ❋</div>
      </div>

      <div class="account-form">
        <label for="accountName">Full Name</label>
        <input
          type="text"
          id="accountName"
          placeholder="Enter your full name"
        />

        <label for="accountEmail">Email Address</label>
        <input type="email" id="accountEmail" placeholder="Enter your email" />

        <label for="accountPhone">Phone Number</label>
        <input
          type="tel"
          id="accountPhone"
          placeholder="Enter your phone number"
        />

        <label for="accountPassword">Password</label>
        <input
          type="password"
          id="accountPassword"
          placeholder="Create a password"
        />

        <label for="accountConfirmPassword">Confirm Password</label>
        <input
          type="password"
          id="accountConfirmPassword"
          placeholder="Confirm your password"
        />

        <button type="button" onclick="createAccount()">Create Account</button>
        <button
          type="button"
          class="whatsapp-send-btn"
          onclick="sendAccountInfoBySmsAndWhatsApp('sms')"
        >
          Send Account Info by SMS
        </button>
        <button
          type="button"
          class="whatsapp-send-btn"
          onclick="sendAccountInfoBySmsAndWhatsApp('whatsapp')"
        >
          Send Account Info by WhatsApp
        </button>
        <div class="account-message" id="accountMessage"></div>
      </div>
    </div>

    <!-- MESSAGES INBOX PAGE -->
    <div class="page messages-inbox-page" id="messagesInbox">
      <div class="messages-inbox-header">
        <div class="section-decoration">✦ ❋ ✦</div>
        <h1>Messages Inbox</h1>
        <p>
          View incoming requests, reply to clients, and keep your outgoing
          messages in one organised inbox.
        </p>
        <div class="section-decoration">❋ ✦ ❋</div>
      </div>

      <div class="messages-inbox-shell">
        <div class="messages-inbox-sidebar">
          <div class="messages-inbox-stats">
            <div class="stat-card">
              <strong id="inboxUnreadCount">0</strong>
              <span>Unread</span>
            </div>
            <div class="stat-card">
              <strong id="inboxSentCount">0</strong>
              <span>Sent</span>
            </div>
          </div>

          <div class="messages-inbox-compose">
            <h3>Compose message</h3>
            <label for="inboxRecipient">To</label>
            <input
              id="inboxRecipient"
              type="text"
              placeholder="Client name or email"
            />

            <label for="inboxSubject">Subject</label>
            <input id="inboxSubject" type="text" placeholder="Enter subject" />

            <label for="inboxBody">Message</label>
            <textarea
              id="inboxBody"
              placeholder="Write your message here..."
            ></textarea>

            <button type="button" onclick="sendInboxMessage()">
              Send Message
            </button>
            <div class="account-message" id="inboxStatus"></div>
          </div>
        </div>

        <div class="messages-inbox-main">
          <div class="message-tabs">
            <button
              type="button"
              class="message-tab active"
              data-view="incoming"
              onclick="switchInboxView('incoming')"
            >
              Incoming
            </button>
            <button
              type="button"
              class="message-tab"
              data-view="outgoing"
              onclick="switchInboxView('outgoing')"
            >
              Outgoing
            </button>
          </div>
          <div class="messages-inbox-list" id="messagesInboxList"></div>
        </div>
      </div>
    </div>

    <!-- LIVE CHAT PAGE -->
    <div class="page livechat-page" id="livechat">
      <div class="livechat-header">
        <h1>Live Chat Support</h1>
        <p style="color: rgba(255, 255, 255, 0.7); margin: 0">
          Connect with our team for instant assistance
        </p>
      </div>

      <div class="livechat-container">
        <!-- Agents Sidebar -->
        <div class="chat-sidebar">
          <div class="agent-item active" onclick="selectAgent(0)">
            <div class="agent-avatar">MC</div>
            <div class="agent-info">
              <div class="agent-name">Moses Kabugo</div>
              <div class="agent-status">Online</div>
            </div>
          </div>
          <div class="agent-item" onclick="selectAgent(1)">
            <div class="agent-avatar">NL</div>
            <div class="agent-info">
              <div class="agent-name">Nekesa Lydia</div>
              <div class="agent-status">Online</div>
            </div>
          </div>
          <div class="agent-item" onclick="selectAgent(2)">
            <div class="agent-avatar">OD</div>
            <div class="agent-info">
              <div class="agent-name">Support Team</div>
              <div class="agent-status">Online</div>
            </div>
          </div>
        </div>

        <!-- Chat Main -->
        <div class="chat-main">
          <div class="chat-header">
            <h3 id="activeAgentName">Moses Kabugo</h3>
          </div>
          <div class="chat-messages" id="chatMessages">
            <div class="chat-message">
              <div class="message-avatar">MC</div>
              <div class="message-content">
                <div class="message-text">
                  Hello! 👋 Welcome to Bridal Concepts Uganda. How can I help
                  you today?
                </div>
                <div class="message-time">10:30 AM</div>
              </div>
            </div>
          </div>
          <div class="chat-input-area">
            <input
              type="text"
              id="messageInput"
              placeholder="Type your message..."
              onkeypress="handleKeyPress(event)"
            />
            <button class="chat-send-btn" onclick="sendMessage()">Send</button>
          </div>
        </div>
      </div>
    </div>

    <!-- RENTAL ITEMS PAGE -->
    <div class="page rental-page" id="rentals">
      <div class="rental-hero">
        <h1>Decoration Rental Items</h1>
        <p>
          Choose the decoration items you need and pick your preferred price
          option. We will send your selected rental request directly to
          WhatsApp.
        </p>
      </div>

      <div class="rental-grid">
        <div class="rental-category active">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Tents</strong>
              <span class="rental-range"
                >Price range: UGX 50,000 – 15,000,000</span
              >
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>
              Choose the tent option, quantity, and color that fit your event.
            </p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="tents"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('tents')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="tents"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('tents')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="tents"
                    onchange="updateRentalSelectionForItem('tents')"
                  >
                    <option value="">Select a tent type</option>
                    <option
                      value="50000"
                      data-label="Ordinary Tents - 50 Seater"
                      data-item-type="Ordinary Tents - 50 Seater"
                    >
                      Ordinary Tents • 50 Seater • UGX 50,000
                    </option>
                    <option
                      value="100000"
                      data-label="Ordinary Tents - 100 Seater"
                      data-item-type="Ordinary Tents - 100 Seater"
                    >
                      Ordinary Tents • 100 Seater • UGX 100,000
                    </option>
                    <option
                      value="150000"
                      data-label="Pagora Tents - 70 Seater"
                      data-item-type="Pagora Tents - 70 Seater"
                    >
                      Pagora Tents • 70 Seater • UGX 150,000
                    </option>
                    <option
                      value="200000"
                      data-label="Pagora Tents - 100 Seater"
                      data-item-type="Pagora Tents - 100 Seater"
                    >
                      Pagora Tents • 100 Seater • UGX 200,000
                    </option>
                    <option
                      value="2500000"
                      data-label="Mulflex Tents - 150 Seater"
                      data-item-type="Mulflex Tents - 150 Seater"
                    >
                      Mulflex Tents • 150 Seater • UGX 2,500,000
                    </option>
                    <option
                      value="3000000"
                      data-label="Mulflex Tents - 200 Seater"
                      data-item-type="Mulflex Tents - 200 Seater"
                    >
                      Mulflex Tents • 200 Seater • UGX 3,000,000
                    </option>
                    <option
                      value="5000000"
                      data-label="Mulflex Tents - 300 Seater"
                      data-item-type="Mulflex Tents - 300 Seater"
                    >
                      Mulflex Tents • 300 Seater • UGX 5,000,000
                    </option>
                    <option
                      value="6500000"
                      data-label="Mulflex Tents - 400 Seater"
                      data-item-type="Mulflex Tents - 400 Seater"
                    >
                      Mulflex Tents • 400 Seater • UGX 6,500,000
                    </option>
                    <option
                      value="7000000"
                      data-label="Mega Tents - 500 Seater"
                      data-item-type="Mega Tents - 500 Seater"
                    >
                      Mega Tents • 500 Seater • UGX 7,000,000
                    </option>
                    <option
                      value="8500000"
                      data-label="Mega Tents - 600 Seater"
                      data-item-type="Mega Tents - 600 Seater"
                    >
                      Mega Tents • 600 Seater • UGX 8,500,000
                    </option>
                    <option
                      value="10000000"
                      data-label="Mega Tents - 800 Seater"
                      data-item-type="Mega Tents - 800 Seater"
                    >
                      Mega Tents • 800 Seater • UGX 10,000,000
                    </option>
                    <option
                      value="15000000"
                      data-label="Mega Tents - 1000 Seater"
                      data-item-type="Mega Tents - 1000 Seater"
                    >
                      Mega Tents • 1000 Seater • UGX 15,000,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Napkins</strong>
              <span class="rental-range">Price range: UGX 500 – 2,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the napkin package, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="napkins"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('napkins')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="napkins"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('napkins')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="napkins"
                    onchange="updateRentalSelectionForItem('napkins')"
                  >
                    <option value="">Select a napkin type</option>
                    <option value="500" data-label="Cotton - 500">
                      Cotton • UGX 500
                    </option>
                    <option value="1000" data-label="Silk - 1,000">
                      Silk • UGX 1,000
                    </option>
                    <option value="2000" data-label="Oganza - 2,000">
                      Oganza • UGX 2,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Glasses</strong>
              <span class="rental-range">Price range: UGX 500 – 1,500</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the glass type, quantity, and color for your event.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="glasses"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('glasses')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="glasses"
                    type="text"
                    placeholder="e.g. clear"
                    oninput="updateRentalSelectionForItem('glasses')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="glasses"
                    onchange="updateRentalSelectionForItem('glasses')"
                  >
                    <option value="">Select a glass type</option>
                    <option value="500" data-label="Water Glasses">
                      Water • UGX 500
                    </option>
                    <option value="1500" data-label="Wine Glasses">
                      Wine • UGX 1,500
                    </option>
                    <option value="1000" data-label="Multipurpose Glasses">
                      Multipurpose • UGX 1,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Chargerplates</strong>
              <span class="rental-range">Price range: UGX 500 – 2,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the chargerplate type, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="chargerplates"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('chargerplates')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="chargerplates"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('chargerplates')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="chargerplates"
                    onchange="updateRentalSelectionForItem('chargerplates')"
                  >
                    <option value="">Select a chargerplate type</option>
                    <option value="500" data-label="Plastic Chargerplates">
                      Plastic • UGX 500
                    </option>
                    <option value="1000" data-label="Glass Chargerplates">
                      Glass • UGX 1,000
                    </option>
                    <option value="2000" data-label="Pair Chargerplates">
                      Pair • UGX 2,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Chairs</strong>
              <span class="rental-range">Price range: UGX 500 – 40,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>
              Choose the chair package, quantity, and color that fit your setup.
            </p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="chairs"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('chairs')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="chairs"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('chairs')"
                  />
                </label>
                <label>
                  Price
                  <select
                    class="rental-price-select"
                    data-item="chairs"
                    onchange="updateRentalSelectionForItem('chairs')"
                  >
                    <option value="">Select a chair price</option>
                    <option value="500" data-label="Chair Package - 500">
                      Chair Package • UGX 500
                    </option>
                    <option value="5000" data-label="Chair Package - 5,000">
                      Chair Package • UGX 5,000
                    </option>
                    <option value="10000" data-label="Chair Package - 10,000">
                      Chair Package • UGX 10,000
                    </option>
                    <option value="15000" data-label="Chair Package - 15,000">
                      Chair Package • UGX 15,000
                    </option>
                    <option value="20000" data-label="Chair Package - 20,000">
                      Chair Package • UGX 20,000
                    </option>
                    <option value="25000" data-label="Chair Package - 25,000">
                      Chair Package • UGX 25,000
                    </option>
                    <option value="30000" data-label="Chair Package - 30,000">
                      Chair Package • UGX 30,000
                    </option>
                    <option value="40000" data-label="Chair Package - 40,000">
                      Chair Package • UGX 40,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Centre Pieces</strong>
              <span class="rental-range"
                >Price range: UGX 10,000 – 100,000</span
              >
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the centerpiece type, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="centerpieces"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('centerpieces')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="centerpieces"
                    type="text"
                    placeholder="e.g. gold"
                    oninput="updateRentalSelectionForItem('centerpieces')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="centerpieces"
                    onchange="updateRentalSelectionForItem('centerpieces')"
                  >
                    <option value="">Select a centerpiece type</option>
                    <option value="50000" data-label="Vessels - 50,000">
                      Vessels • UGX 50,000
                    </option>
                    <option value="10000" data-label="Vessels - 10,000">
                      Vessels • UGX 10,000
                    </option>
                    <option value="15000" data-label="Vessels - 15,000">
                      Vessels • UGX 15,000
                    </option>
                    <option value="20000" data-label="Vessels - 20,000">
                      Vessels • UGX 20,000
                    </option>
                    <option
                      value="10000"
                      data-label="Short Centre Pieces - 10,000"
                    >
                      Short Centre Pieces • UGX 10,000
                    </option>
                    <option
                      value="20000"
                      data-label="Short Centre Pieces - 20,000"
                    >
                      Short Centre Pieces • UGX 20,000
                    </option>
                    <option
                      value="25000"
                      data-label="Long Centre Pieces - 25,000"
                    >
                      Long Centre Pieces • UGX 25,000
                    </option>
                    <option
                      value="30000"
                      data-label="Long Centre Pieces - 30,000"
                    >
                      Long Centre Pieces • UGX 30,000
                    </option>
                    <option value="35000" data-label="Candle Labras - 35,000">
                      Candle Labras • UGX 35,000
                    </option>
                    <option value="50000" data-label="Candle Labras - 50,000">
                      Candle Labras • UGX 50,000
                    </option>
                    <option value="60000" data-label="Candle Labras - 60,000">
                      Candle Labras • UGX 60,000
                    </option>
                    <option value="100000" data-label="Candle Labras - 100,000">
                      Candle Labras • UGX 100,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Tables</strong>
              <span class="rental-range"
                >Price range: UGX 10,000 – 300,000</span
              >
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the table size, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="tables"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('tables')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="tables"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('tables')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="tables"
                    onchange="updateRentalSelectionForItem('tables')"
                  >
                    <option value="">Select a table type</option>
                    <option
                      value="10000"
                      data-label="Round Tables Wood - 10,000"
                    >
                      Round Tables Wood • UGX 10,000
                    </option>
                    <option
                      value="10000"
                      data-label="Rectangular Tables Wood - 10,000"
                    >
                      Rectangular Tables Wood • UGX 10,000
                    </option>
                    <option
                      value="100000"
                      data-label="Round Tables Glass - 100,000"
                    >
                      Round Tables Glass • UGX 100,000
                    </option>
                    <option
                      value="150000"
                      data-label="Round Tables Glass - 150,000"
                    >
                      Round Tables Glass • UGX 150,000
                    </option>
                    <option
                      value="200000"
                      data-label="Round Tables Glass - 200,000"
                    >
                      Round Tables Glass • UGX 200,000
                    </option>
                    <option
                      value="250000"
                      data-label="Round Tables Glass - 250,000"
                    >
                      Round Tables Glass • UGX 250,000
                    </option>
                    <option
                      value="300000"
                      data-label="Round Tables Glass - 300,000"
                    >
                      Round Tables Glass • UGX 300,000
                    </option>
                    <option
                      value="100000"
                      data-label="Rectangular Tables Glass - 100,000"
                    >
                      Rectangular Tables Glass • UGX 100,000
                    </option>
                    <option
                      value="150000"
                      data-label="Rectangular Tables Glass - 150,000"
                    >
                      Rectangular Tables Glass • UGX 150,000
                    </option>
                    <option
                      value="250000"
                      data-label="Rectangular Tables Glass - 250,000"
                    >
                      Rectangular Tables Glass • UGX 250,000
                    </option>
                    <option
                      value="300000"
                      data-label="Rectangular Tables Glass - 300,000"
                    >
                      Rectangular Tables Glass • UGX 300,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Table Covers</strong>
              <span class="rental-range">Price range: UGX 5,000 – 20,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the table cover material, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="tablecovers"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('tablecovers')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="tablecovers"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('tablecovers')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="tablecovers"
                    onchange="updateRentalSelectionForItem('tablecovers')"
                  >
                    <option value="">Select a table cover type</option>
                    <option value="5000" data-label="Cotton Table Covers">
                      Cotton • UGX 5,000
                    </option>
                    <option value="10000" data-label="Silk Table Covers">
                      Silk • UGX 10,000
                    </option>
                    <option value="20000" data-label="Oganza Table Covers">
                      Oganza • UGX 20,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Chair Covers</strong>
              <span class="rental-range">Price range: UGX 800 – 1,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the chair cover material, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="chaircovers"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('chaircovers')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="chaircovers"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('chaircovers')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="chaircovers"
                    onchange="updateRentalSelectionForItem('chaircovers')"
                  >
                    <option value="">Select a chair cover type</option>
                    <option value="800" data-label="Silk Chair Covers - 800">
                      Silk • UGX 800
                    </option>
                    <option value="1000" data-label="Silk Chair Covers - 1000">
                      Silk • UGX 1,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Lighting</strong>
              <span class="rental-range">Price range: UGX 2,000 – 200,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the lighting type, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="lighting"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('lighting')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="lighting"
                    type="text"
                    placeholder="e.g. warm white"
                    oninput="updateRentalSelectionForItem('lighting')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="lighting"
                    onchange="updateRentalSelectionForItem('lighting')"
                  >
                    <option value="">Select a lighting type</option>
                    <option value="10000" data-label="Power Cans - 10,000">
                      Power Cans • UGX 10,000
                    </option>
                    <option value="15000" data-label="Power Cans - 15,000">
                      Power Cans • UGX 15,000
                    </option>
                    <option value="20000" data-label="Power Cans - 20,000">
                      Power Cans • UGX 20,000
                    </option>
                    <option value="10000" data-label="Fradelights - 10,000">
                      Fradelights • UGX 10,000
                    </option>
                    <option value="20000" data-label="Fradelights - 20,000">
                      Fradelights • UGX 20,000
                    </option>
                    <option value="30000" data-label="Fradelights - 30,000">
                      Fradelights • UGX 30,000
                    </option>
                    <option
                      value="2000"
                      data-label="Gold Bulbs For Sealing - 2,000"
                    >
                      Gold Bulbs For Sealing • UGX 2,000
                    </option>
                    <option
                      value="5000"
                      data-label="Gold Bulbs For Sealing - 5,000"
                    >
                      Gold Bulbs For Sealing • UGX 5,000
                    </option>
                    <option
                      value="10000"
                      data-label="Gold Bulbs For Sealing - 10,000"
                    >
                      Gold Bulbs For Sealing • UGX 10,000
                    </option>
                    <option
                      value="100000"
                      data-label="Moving Heads / Beam Lights - 100,000"
                    >
                      Moving Heads / Beam Lights • UGX 100,000
                    </option>
                    <option
                      value="150000"
                      data-label="Moving Heads / Beam Lights - 150,000"
                    >
                      Moving Heads / Beam Lights • UGX 150,000
                    </option>
                    <option
                      value="200000"
                      data-label="Moving Heads / Beam Lights - 200,000"
                    >
                      Moving Heads / Beam Lights • UGX 200,000
                    </option>
                    <option value="10000" data-label="Canopylights - 10,000">
                      Canopylights • UGX 10,000
                    </option>
                    <option value="15000" data-label="Canopylights - 15,000">
                      Canopylights • UGX 15,000
                    </option>
                    <option value="20000" data-label="Canopylights - 20,000">
                      Canopylights • UGX 20,000
                    </option>
                    <option value="20000" data-label="Striplights - 20,000">
                      Striplights • UGX 20,000
                    </option>
                    <option value="30000" data-label="Striplights - 30,000">
                      Striplights • UGX 30,000
                    </option>
                    <option value="50000" data-label="Striplights - 50,000">
                      Striplights • UGX 50,000
                    </option>
                    <option value="100000" data-label="Striplights - 100,000">
                      Striplights • UGX 100,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Special Effects</strong>
              <span class="rental-range"
                >Price range: UGX 30,000 – 2,000,000</span
              >
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the special effect, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="specialeffects"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('specialeffects')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="specialeffects"
                    type="text"
                    placeholder="e.g. gold"
                    oninput="updateRentalSelectionForItem('specialeffects')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="specialeffects"
                    onchange="updateRentalSelectionForItem('specialeffects')"
                  >
                    <option value="">Select a special effect</option>
                    <option value="50000" data-label="Fireworks - 50,000">
                      Fireworks • UGX 50,000
                    </option>
                    <option value="100000" data-label="Fireworks - 100,000">
                      Fireworks • UGX 100,000
                    </option>
                    <option value="200000" data-label="Fireworks - 200,000">
                      Fireworks • UGX 200,000
                    </option>
                    <option value="30000" data-label="Fire Crackers - 30,000">
                      Fire Crackers • UGX 30,000
                    </option>
                    <option value="60000" data-label="Fire Crackers - 60,000">
                      Fire Crackers • UGX 60,000
                    </option>
                    <option value="150000" data-label="Fire Crackers - 150,000">
                      Fire Crackers • UGX 150,000
                    </option>
                    <option value="200000" data-label="Smoke Machine - 200,000">
                      Smoke Machine • UGX 200,000
                    </option>
                    <option value="350000" data-label="Smoke Machine - 350,000">
                      Smoke Machine • UGX 350,000
                    </option>
                    <option value="500000" data-label="Fog Machine - 500,000">
                      Fog Machine • UGX 500,000
                    </option>
                    <option value="800000" data-label="Fog Machine - 800,000">
                      Fog Machine • UGX 800,000
                    </option>
                    <option
                      value="1500000"
                      data-label="Fog Machine - 1,500,000"
                    >
                      Fog Machine • UGX 1,500,000
                    </option>
                    <option
                      value="2000000"
                      data-label="Fog Machine - 2,000,000"
                    >
                      Fog Machine • UGX 2,000,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Screens</strong>
              <span class="rental-range"
                >Price range: UGX 2,000,000 – 20,000,000</span
              >
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the screen size, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="screens"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('screens')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="screens"
                    type="text"
                    placeholder="e.g. black"
                    oninput="updateRentalSelectionForItem('screens')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="screens"
                    onchange="updateRentalSelectionForItem('screens')"
                  >
                    <option value="">Select a screen size</option>
                    <option value="2000000" data-label="Screen - 2,000,000">
                      Screen • UGX 2,000,000
                    </option>
                    <option value="3500000" data-label="Screen - 3,500,000">
                      Screen • UGX 3,500,000
                    </option>
                    <option value="5000000" data-label="Screen - 5,000,000">
                      Screen • UGX 5,000,000
                    </option>
                    <option value="8000000" data-label="Screen - 8,000,000">
                      Screen • UGX 8,000,000
                    </option>
                    <option value="12000000" data-label="Screen - 12,000,000">
                      Screen • UGX 12,000,000
                    </option>
                    <option value="15000000" data-label="Screen - 15,000,000">
                      Screen • UGX 15,000,000
                    </option>
                    <option value="20000000" data-label="Screen - 20,000,000">
                      Screen • UGX 20,000,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Boards</strong>
              <span class="rental-range">Price range: UGX 10,000 – 15,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the board type, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="boards"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('boards')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="boards"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('boards')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="boards"
                    onchange="updateRentalSelectionForItem('boards')"
                  >
                    <option value="">Select a board option</option>
                    <option value="10000" data-label="Board - 10,000">
                      Board • UGX 10,000
                    </option>
                    <option value="15000" data-label="Board - 15,000">
                      Board • UGX 15,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Green Carpets</strong>
              <span class="rental-range"
                >Price range: UGX 25,000 – 500,000</span
              >
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the green carpet option, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="greencarpets"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('greencarpets')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="greencarpets"
                    type="text"
                    placeholder="e.g. green"
                    oninput="updateRentalSelectionForItem('greencarpets')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="greencarpets"
                    onchange="updateRentalSelectionForItem('greencarpets')"
                  >
                    <option value="">Select a green carpet option</option>
                    <option value="25000" data-label="Green Carpet - 25,000">
                      Green Carpet • UGX 25,000
                    </option>
                    <option value="30000" data-label="Green Carpet - 30,000">
                      Green Carpet • UGX 30,000
                    </option>
                    <option value="50000" data-label="Green Carpet - 50,000">
                      Green Carpet • UGX 50,000
                    </option>
                    <option value="100000" data-label="Green Carpet - 100,000">
                      Green Carpet • UGX 100,000
                    </option>
                    <option value="150000" data-label="Green Carpet - 150,000">
                      Green Carpet • UGX 150,000
                    </option>
                    <option value="200000" data-label="Green Carpet - 200,000">
                      Green Carpet • UGX 200,000
                    </option>
                    <option value="300000" data-label="Green Carpet - 300,000">
                      Green Carpet • UGX 300,000
                    </option>
                    <option value="500000" data-label="Green Carpet - 500,000">
                      Green Carpet • UGX 500,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Red Carpets</strong>
              <span class="rental-range"
                >Price range: UGX 30,000 – 200,000</span
              >
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the red carpet option, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="redcarpets"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('redcarpets')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="redcarpets"
                    type="text"
                    placeholder="e.g. red"
                    oninput="updateRentalSelectionForItem('redcarpets')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="redcarpets"
                    onchange="updateRentalSelectionForItem('redcarpets')"
                  >
                    <option value="">Select a red carpet option</option>
                    <option value="30000" data-label="Red Carpet - 30,000">
                      Red Carpet • UGX 30,000
                    </option>
                    <option value="50000" data-label="Red Carpet - 50,000">
                      Red Carpet • UGX 50,000
                    </option>
                    <option value="100000" data-label="Red Carpet - 100,000">
                      Red Carpet • UGX 100,000
                    </option>
                    <option value="150000" data-label="Red Carpet - 150,000">
                      Red Carpet • UGX 150,000
                    </option>
                    <option value="200000" data-label="Red Carpet - 200,000">
                      Red Carpet • UGX 200,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Stretchers</strong>
              <span class="rental-range">Price range: UGX 10,000 – 50,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the stretcher option, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="stretchers"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('stretchers')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="stretchers"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('stretchers')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="stretchers"
                    onchange="updateRentalSelectionForItem('stretchers')"
                  >
                    <option value="">Select a stretcher option</option>
                    <option value="10000" data-label="Stretchers - 10,000">
                      Stretchers • UGX 10,000
                    </option>
                    <option value="20000" data-label="Stretchers - 20,000">
                      Stretchers • UGX 20,000
                    </option>
                    <option value="35000" data-label="Stretchers - 35,000">
                      Stretchers • UGX 35,000
                    </option>
                    <option value="50000" data-label="Stretchers - 50,000">
                      Stretchers • UGX 50,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Swags</strong>
              <span class="rental-range">Price range: UGX 2,000 – 5,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the swag option, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="swags"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('swags')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="swags"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('swags')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="swags"
                    onchange="updateRentalSelectionForItem('swags')"
                  >
                    <option value="">Select a swag option</option>
                    <option value="2000" data-label="Swags - 2,000">
                      Swags • UGX 2,000
                    </option>
                    <option value="3000" data-label="Swags - 3,000">
                      Swags • UGX 3,000
                    </option>
                    <option value="5000" data-label="Swags - 5,000">
                      Swags • UGX 5,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Draps</strong>
              <span class="rental-range">Price range: UGX 10,000 – 20,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the drape option, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="draps"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('draps')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="draps"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('draps')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="draps"
                    onchange="updateRentalSelectionForItem('draps')"
                  >
                    <option value="">Select a drape option</option>
                    <option value="10000" data-label="Draps - 10,000">
                      Draps • UGX 10,000
                    </option>
                    <option value="15000" data-label="Draps - 15,000">
                      Draps • UGX 15,000
                    </option>
                    <option value="20000" data-label="Draps - 20,000">
                      Draps • UGX 20,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Photobooth Concepts</strong>
              <span class="rental-range"
                >Price range: UGX 1,000,000 – 10,000,000</span
              >
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the photobooth concept, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="photobooth"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('photobooth')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="photobooth"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('photobooth')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="photobooth"
                    onchange="updateRentalSelectionForItem('photobooth')"
                  >
                    <option value="">Select a photobooth concept</option>
                    <option
                      value="1000000"
                      data-label="Photobooth Concept - 1,000,000"
                    >
                      Photobooth Concept • UGX 1,000,000
                    </option>
                    <option
                      value="1500000"
                      data-label="Photobooth Concept - 1,500,000"
                    >
                      Photobooth Concept • UGX 1,500,000
                    </option>
                    <option
                      value="2000000"
                      data-label="Photobooth Concept - 2,000,000"
                    >
                      Photobooth Concept • UGX 2,000,000
                    </option>
                    <option
                      value="2500000"
                      data-label="Photobooth Concept - 2,500,000"
                    >
                      Photobooth Concept • UGX 2,500,000
                    </option>
                    <option
                      value="3000000"
                      data-label="Photobooth Concept - 3,000,000"
                    >
                      Photobooth Concept • UGX 3,000,000
                    </option>
                    <option
                      value="5000000"
                      data-label="Photobooth Concept - 5,000,000"
                    >
                      Photobooth Concept • UGX 5,000,000
                    </option>
                    <option
                      value="10000000"
                      data-label="Photobooth Concept - 10,000,000"
                    >
                      Photobooth Concept • UGX 10,000,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Walkway Concepts</strong>
              <span class="rental-range"
                >Price range: UGX 300,000 – 1,000,000</span
              >
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the walkway concept, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="walkway"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('walkway')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="walkway"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('walkway')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="walkway"
                    onchange="updateRentalSelectionForItem('walkway')"
                  >
                    <option value="">Select a walkway concept</option>
                    <option
                      value="300000"
                      data-label="Walkway Concept - 300,000"
                    >
                      Walkway Concept • UGX 300,000
                    </option>
                    <option
                      value="500000"
                      data-label="Walkway Concept - 500,000"
                    >
                      Walkway Concept • UGX 500,000
                    </option>
                    <option
                      value="700000"
                      data-label="Walkway Concept - 700,000"
                    >
                      Walkway Concept • UGX 700,000
                    </option>
                    <option
                      value="1000000"
                      data-label="Walkway Concept - 1,000,000"
                    >
                      Walkway Concept • UGX 1,000,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Bridal Background</strong>
              <span class="rental-range"
                >Price range: UGX 1,000,000 – 10,000,000</span
              >
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the bridal background concept, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="bridalbackground"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('bridalbackground')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="bridalbackground"
                    type="text"
                    placeholder="e.g. white"
                    oninput="updateRentalSelectionForItem('bridalbackground')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="bridalbackground"
                    onchange="updateRentalSelectionForItem('bridalbackground')"
                  >
                    <option value="">Select a bridal background concept</option>
                    <option
                      value="500000"
                      data-label="Bridal Background - 500,000"
                    >
                      Bridal Background • UGX 500,000
                    </option>
                    <option
                      value="1000000"
                      data-label="Bridal Background - 1,000,000"
                    >
                      Bridal Background • UGX 1,000,000
                    </option>
                    <option
                      value="2000000"
                      data-label="Bridal Background - 2,000,000"
                    >
                      Bridal Background • UGX 2,000,000
                    </option>
                    <option
                      value="3000000"
                      data-label="Bridal Background - 3,000,000"
                    >
                      Bridal Background • UGX 3,000,000
                    </option>
                    <option
                      value="5000000"
                      data-label="Bridal Background - 5,000,000"
                    >
                      Bridal Background • UGX 5,000,000
                    </option>
                    <option
                      value="8000000"
                      data-label="Bridal Background - 8,000,000"
                    >
                      Bridal Background • UGX 8,000,000
                    </option>
                    <option
                      value="10000000"
                      data-label="Bridal Background - 10,000,000"
                    >
                      Bridal Background • UGX 10,000,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>

        <div class="rental-category">
          <button
            class="rental-category-header"
            onclick="toggleRentalCategory(this.parentElement)"
          >
            <span>
              <strong>Cutleries</strong>
              <span class="rental-range">Price range: UGX 2,000 – 3,000</span>
            </span>
            <span class="rental-toggle">+</span>
          </button>
          <div class="rental-category-body">
            <p>Select the cutlery set, quantity, and color.</p>
            <div class="rental-option-list">
              <div class="rental-option-controls">
                <label>
                  Quantity
                  <input
                    class="rental-quantity-input"
                    data-item="cutleries"
                    type="number"
                    min="1"
                    value="1"
                    oninput="updateRentalSelectionForItem('cutleries')"
                  />
                </label>
                <label>
                  Color
                  <input
                    class="rental-color-input"
                    data-item="cutleries"
                    type="text"
                    placeholder="e.g. silver"
                    oninput="updateRentalSelectionForItem('cutleries')"
                  />
                </label>
                <label>
                  Item Type
                  <select
                    class="rental-price-select"
                    data-item="cutleries"
                    onchange="updateRentalSelectionForItem('cutleries')"
                  >
                    <option value="">Select a cutlery set</option>
                    <option value="2000" data-label="Cutleries - 2,000">
                      Spoon/Fork/Knife Set • UGX 2,000
                    </option>
                    <option value="3000" data-label="Cutleries - 3,000">
                      Premium Cutlery Set • UGX 3,000
                    </option>
                  </select>
                </label>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="rental-summary">
        <h3>Your selected rental items</h3>
        <div id="rentalSummary">No rental items selected yet.</div>
      </div>

      <div class="rental-form">
        <input id="rentalName" type="text" placeholder="Your name" />
        <input
          id="rentalPhone"
          type="text"
          placeholder="Your WhatsApp number"
        />
        <input id="rentalDate" type="text" placeholder="Event date" />
        <input id="rentalVenue" type="text" placeholder="Venue / location" />
        <input id="rentalBudget" type="text" placeholder="Total budget" />
        <input id="rentalTakingDate" type="date" />
        <input id="rentalReturningDate" type="date" />
        <textarea
          id="rentalNotes"
          placeholder="Tell us more about your event or preferred decoration style"
        ></textarea>
        <button onclick="sendRentalDetailsBySmsAndWhatsApp('sms')">
          Send Rental Request by SMS
        </button>
        <button onclick="sendRentalDetailsBySmsAndWhatsApp('whatsapp')">
          Send Rental Request by WhatsApp
        </button>
        <button onclick="sendRentalDetailsByEmail()">
          Send Rental Request via Gmail
        </button>
        <div class="rental-message" id="rentalMessage"></div>
      </div>

      <!-- Terms & Conditions Section -->
      <div class="terms-section" id="termsSection">
        <h2>Terms & Conditions</h2>
        <div class="terms-actions">
          <button class="submit-btn" onclick="downloadTermsPDF()">
            Download Terms & Conditions PDF
          </button>
        </div>

        <h3>1. Acceptance of Terms</h3>
        <p>
          By booking services with <strong>Bridal Concepts Uganda</strong>, you
          agree to these Terms and Conditions. If you do not agree with any part
          of these terms, please do not proceed with the booking.
        </p>

        <h3>2. Service Booking & Reservation</h3>
        <p>
          All event bookings are subject to availability. Once a booking is
          confirmed via WhatsApp or email, a confirmation message will be sent
          to you with event details and pricing. A
          <strong>50% Non-Refundable Deposit</strong> is required to secure your
          reservation. The remaining balance is due
          <strong>7 days before</strong> your event date.
        </p>

        <h3>3. Pricing & Payment</h3>
        <ul>
          <li>
            All prices are quoted in <strong>UGX (Uganda Shilling)</strong> and
            <strong>USD</strong> as of the booking date.
          </li>
          <li>
            Final costs depend on event type, package selection, location, guest
            count, and customization requests.
          </li>
          <li>
            Additional services, customizations, or changes may incur extra
            charges.
          </li>
          <li>
            Payments can be made via
            <strong>Mobile Money (MTN, Airtel, Uganda)</strong>,
            <strong>Bank Transfer</strong>, or <strong>Cash</strong>.
          </li>
        </ul>

        <h3>4. Service Delivery & Timing</h3>
        <ul>
          <li>
            Setup time begins at the agreed time on the event day. Please ensure
            venue access is available.
          </li>
          <li>
            Teardown will occur after the event according to your specified
            schedule.
          </li>
          <li>
            We cover all major regions of Uganda. For locations outside our
            usual service area, delivery charges may apply.
          </li>
          <li>
            Delay due to traffic, weather, or venue access issues may affect
            timing. We will notify you promptly of any delays.
          </li>
        </ul>

        <h3>5. Cancellation & Rescheduling</h3>
        <ul>
          <li>
            <strong>Cancellation 30+ days before event:</strong> 100% refund of
            deposit.
          </li>
          <li>
            <strong>Cancellation 15-29 days before event:</strong> 50% refund of
            deposit.
          </li>
          <li>
            <strong>Cancellation less than 15 days before event:</strong> No
            refund of deposit.
          </li>
          <li>
            <strong>Rescheduling:</strong> Available subject to date
            availability. No additional rescheduling fees for events rescheduled
            within 60 days.
          </li>
          <li>
            Force majeure events (natural disasters, government restrictions)
            may warrant rescheduling without penalty.
          </li>
        </ul>

        <h3>6. Customization & Changes</h3>
        <ul>
          <li>
            Changes to event details (date, time, themes, add-ons) requested
            <strong>7+ days before</strong> the event may be accommodated at no
            extra charge, subject to availability.
          </li>
          <li>
            Changes requested <strong>less than 7 days</strong> before the event
            may incur additional fees.
          </li>
          <li>
            We will confirm all customization requests in writing before
            proceeding.
          </li>
        </ul>

        <h3>7. Liability & Damages</h3>
        <ul>
          <li>
            <strong>Bridal Concepts Uganda</strong> is not liable for unforeseen
            circumstances beyond our control, including but not limited to
            weather events, power outages, or venue access issues.
          </li>
          <li>
            We are responsible for our equipment, décor, and materials. Clients
            are responsible for securing their own event insurance if required.
          </li>
          <li>
            Any damage to client property caused by our team will be assessed
            and compensation arranged fairly.
          </li>
        </ul>

        <h3>8. Photography & Media Rights</h3>
        <ul>
          <li>
            We may take photographs or videos during your event for portfolio
            and marketing purposes unless otherwise requested in writing.
          </li>
          <li>
            By booking with us, you consent to your event being featured on our
            website, social media, and marketing materials.
          </li>
          <li>
            If you object to being photographed, please inform us in advance.
          </li>
        </ul>

        <h3>9. Venue & Access</h3>
        <ul>
          <li>
            Ensure your venue has adequate space for setup, parking, and access
            for our team and equipment.
          </li>
          <li>
            Provide us with any venue-specific restrictions, rules, or
            requirements in advance.
          </li>
          <li>
            We are not responsible for venue issues, conflicts with venue
            management, or access delays.
          </li>
        </ul>

        <h3>10. Guest Count & Final Numbers</h3>
        <ul>
          <li>
            For guest-based pricing (weddings, introductions), provide your
            final confirmed guest count <strong>7 days before</strong> the
            event.
          </li>
          <li>Price adjustments will be calculated based on final numbers.</li>
          <li>
            Any increase in guest count close to the event date may incur rush
            charges.
          </li>
        </ul>

        <h3>11. Conduct & Compliance</h3>
        <ul>
          <li>
            Our team will maintain professional conduct at all times. We respect
            your event's cultural and religious significance.
          </li>
          <li>
            Clients are responsible for ensuring their event complies with all
            local laws and regulations.
          </li>
          <li>
            We reserve the right to refuse service if requests violate ethical
            or legal standards.
          </li>
        </ul>

        <h3>12. Intellectual Property</h3>
        <ul>
          <li>
            All design concepts, themes, and creative layouts developed by
            Bridal Concepts Uganda remain our intellectual property.
          </li>
          <li>
            Individual decorative pieces and materials belong to Bridal Concepts
            Uganda unless purchased separately.
          </li>
        </ul>

        <h3>13. Dispute Resolution</h3>
        <ul>
          <li>
            Any disputes arising from this agreement will be resolved through
            mutual discussion.
          </li>
          <li>
            If unresolved, disputes may be escalated to arbitration or legal
            proceedings as applicable under Uganda law.
          </li>
        </ul>

        <h3>14. Communication & Notifications</h3>
        <ul>
          <li>
            Primary communication will be via
            <strong>WhatsApp, Email, or Phone Calls</strong>.
          </li>
          <li>
            Ensure we have your correct contact details for timely event
            confirmations and updates.
          </li>
          <li>
            You are responsible for responding to our booking inquiries within
            48 hours.
          </li>
        </ul>

        <h3>15. Service Quality Guarantee</h3>
        <ul>
          <li>
            Our team is committed to delivering high-quality event decoration
            and management services.
          </li>
          <li>
            If there are legitimate concerns about service quality, notify us
            immediately (during or within 24 hours after the event).
          </li>
          <li>
            We will address complaints professionally and offer appropriate
            remedies.
          </li>
        </ul>

        <h3>16. Modification of Terms</h3>
        <p>
          <strong>Bridal Concepts Uganda</strong> reserves the right to update
          these Terms and Conditions at any time. Changes will be communicated
          via email or WhatsApp. Continued use of our services implies
          acceptance of updated terms.
        </p>

        <h3>17. Confidentiality</h3>
        <ul>
          <li>
            We maintain confidentiality regarding your event details, budget,
            and personal information.
          </li>
          <li>
            Your information will not be shared with third parties without your
            explicit consent, except for payment processing and logistics.
          </li>
        </ul>

        <h3>18. Contact Us</h3>
        <p>
          For questions regarding these Terms and Conditions, please contact us:
        </p>
        <ul>
          <li><strong>📞 Phone:</strong> 0747378298 / 0751215607</li>
          <li><strong>📱 WhatsApp:</strong> +256 751 215 607</li>
          <li><strong>✉️ Email:</strong> bridalconceptsuganda@gmail.com</li>
        </ul>

        <p
          style="
            text-align: center;
            color: rgba(212, 175, 55, 0.8);
            margin-top: 3rem;
            font-style: italic;
          "
        >
          <strong>Last Updated:</strong> April 2026
        </p>
      </div>
    </div>

    <!-- Footer -->
    <footer>
      <div class="footer-decoration">❋ ✦ ❋</div>
      <p class="footer-slogan">Luxury . Style . Perfection</p>
      <div class="footer-decoration">✦ ❋ ✦</div>
      <div class="footer-contact">
        <span>📞 0747378298</span>
        <span>📱 0751215607</span>
        <span>✉️ bridalconceptsuganda@gmail.com</span>
        <span
          >▶️
          <a
            href="https://www.youtube.com/@bridalconceptsuganda"
            target="_blank"
            rel="noopener"
            >YouTube @bridalconceptsuganda</a
          ></span
        >
      </div>
      <div class="footer-decoration">❋ ✦ ❋</div>
      <p style="color: rgba(255, 255, 255, 0.4); font-size: 0.9rem">
        &copy; 2026 Bridal Concepts Uganda. All rights reserved.
      </p>
    </footer>

    <!-- WhatsApp Float -->
    <div class="whatsapp-float">
      <div class="whatsapp-decoration">✦</div>
      <a href="https://wa.me/256751215607" class="whatsapp-btn" target="_blank">
        <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
          <path
            d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"
          />
        </svg>
        <span>Chat Now</span>
      </a>
      <div class="whatsapp-decoration">✦</div>
    </div>

    <script>
      // Live Wallpaper Animation
      const canvas = document.getElementById("liveWallpaper");
      const ctx = canvas.getContext("2d");
      let particles = [];

      function resizeCanvas() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
      }

      class Particle {
        constructor() {
          this.reset();
        }

        reset() {
          this.x = Math.random() * canvas.width;
          this.y = Math.random() * canvas.height;
          this.size = Math.random() * 2 + 0.5;
          this.speedX = (Math.random() - 0.5) * 0.5;
          this.speedY = (Math.random() - 0.5) * 0.5;
          this.opacity = Math.random() * 0.5 + 0.1;
          this.color = Math.random() > 0.5 ? "#2baf76" : "#b7f2d2";
        }

        update() {
          this.x += this.speedX;
          this.y += this.speedY;

          if (
            this.x < 0 ||
            this.x > canvas.width ||
            this.y < 0 ||
            this.y > canvas.height
          ) {
            this.reset();
          }
        }

        draw() {
          ctx.beginPath();
          ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
          ctx.fillStyle = this.color;
          ctx.globalAlpha = this.opacity;
          ctx.fill();
          ctx.globalAlpha = 1;
        }
      }

      function initParticles() {
        particles = [];
        const particleCount = window.innerWidth < 768 ? 30 : 60;
        for (let i = 0; i < particleCount; i++) {
          particles.push(new Particle());
        }
      }

      function animateParticles() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);

        const gradient = ctx.createRadialGradient(
          canvas.width / 2,
          canvas.height / 2,
          0,
          canvas.width / 2,
          canvas.height / 2,
          canvas.width,
        );
        gradient.addColorStop(0, "#0a0a0a");
        gradient.addColorStop(1, "#050505");
        ctx.fillStyle = gradient;
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        particles.forEach((particle) => {
          particle.update();
          particle.draw();
        });

        particles.forEach((a, i) => {
          particles.slice(i + 1).forEach((b) => {
            const dx = a.x - b.x;
            const dy = a.y - b.y;
            const distance = Math.sqrt(dx * dx + dy * dy);

            if (distance < 100) {
              ctx.beginPath();
              ctx.strokeStyle = "#2baf76";
              ctx.globalAlpha = 0.1 * (1 - distance / 100);
              ctx.lineWidth = 0.5;
              ctx.moveTo(a.x, a.y);
              ctx.lineTo(b.x, b.y);
              ctx.stroke();
              ctx.globalAlpha = 1;
            }
          });
        });

        requestAnimationFrame(animateParticles);
      }

      window.addEventListener("resize", () => {
        resizeCanvas();
        initParticles();
      });

      resizeCanvas();
      initParticles();
      animateParticles();

      const adminAuthKey = "bridalConceptsAdminAuth";

      function isValidAdminCredentials(username, password) {
        const normalizedUsername = (username || "").trim().toLowerCase();
        const normalizedPassword = (password || "")
          .trim()
          .replace(/\s+/g, "")
          .toLowerCase();
        const isKnownUsername =
          normalizedUsername === "admin@bridalconcepts.com" ||
          normalizedUsername === "admin" ||
          normalizedUsername.endsWith("@bridalconcepts.com");
        const isKnownPassword = normalizedPassword === "0759317775@l";
        return isKnownUsername && isKnownPassword;
      }

      function updateAdminNav() {
        const adminNavLink = document.getElementById("adminNavLink");
        if (!adminNavLink) return;
        adminNavLink.textContent =
          localStorage.getItem(adminAuthKey) === "true"
            ? "Admin Panel"
            : "Admin";
      }

      function openAdminLogin(evt) {
        if (evt && evt.preventDefault) {
          evt.preventDefault();
        }
        const overlay = document.getElementById("adminLoginOverlay");
        const error = document.getElementById("adminLoginError");
        if (overlay) overlay.classList.add("active");
        if (error) error.textContent = "";
        const usernameInput = document.getElementById("adminUsername");
        if (usernameInput) usernameInput.focus();
      }

      function closeAdminLogin() {
        const overlay = document.getElementById("adminLoginOverlay");
        if (overlay) overlay.classList.remove("active");
      }

      function handleAdminLogin(event) {
        event.preventDefault();
        const username = document.getElementById("adminUsername")?.value || "";
        const password = document.getElementById("adminPassword")?.value || "";
        const error = document.getElementById("adminLoginError");

        if (isValidAdminCredentials(username, password)) {
          localStorage.setItem(adminAuthKey, "true");
          updateAdminNav();
          closeAdminLogin();
          showPage("admin");
          return;
        }

        if (error) {
          error.textContent =
            "Invalid admin credentials. Please use admin@bridalconcepts.com and 0759317775@L.";
        }
        const passwordInput = document.getElementById("adminPassword");
        if (passwordInput) passwordInput.value = "";
      }

      function logoutAdmin(evt) {
        if (evt && evt.preventDefault) {
          evt.preventDefault();
        }
        localStorage.removeItem(adminAuthKey);
        updateAdminNav();
        showPage("home");
      }

      function getPageOrder() {
        return [
          "home",
          "about",
          "team",
          "services",
          "rentals",
          "book",
          "questionnaire",
          "locations",
          "myAccount",
          "messagesInbox",
          "livechat",
          "admin",
        ].filter((pageId) => document.getElementById(pageId));
      }

      function buildPageNavigation() {
        const pageOrder = getPageOrder();
        document.querySelectorAll(".page").forEach((page) => {
          if (page.querySelector(".page-nav-controls")) return;
          const pageIndex = pageOrder.indexOf(page.id);
          if (pageIndex === -1) return;

          const controls = document.createElement("div");
          controls.className = "page-nav-controls";

          const prevBtn = document.createElement("button");
          prevBtn.type = "button";
          prevBtn.className = "page-nav-btn";
          prevBtn.textContent = "← Back";
          prevBtn.disabled = pageIndex === 0;
          prevBtn.addEventListener("click", (evt) => {
            evt.preventDefault();
            const targetIndex = pageIndex > 0 ? pageIndex - 1 : 0;
            showPage(pageOrder[targetIndex]);
          });

          const title = document.createElement("div");
          title.className = "page-nav-title";
          title.textContent = `${pageIndex + 1} / ${pageOrder.length}`;

          const nextBtn = document.createElement("button");
          nextBtn.type = "button";
          nextBtn.className = "page-nav-btn";
          nextBtn.textContent = "Next →";
          nextBtn.disabled = pageIndex === pageOrder.length - 1;
          nextBtn.addEventListener("click", (evt) => {
            evt.preventDefault();
            const targetIndex =
              pageIndex < pageOrder.length - 1 ? pageIndex + 1 : pageIndex;
            showPage(pageOrder[targetIndex]);
          });

          controls.appendChild(prevBtn);
          controls.appendChild(title);
          controls.appendChild(nextBtn);
          page.appendChild(controls);
        });
      }

      // Page Navigation
      function hasClientAccount() {
        try {
          const stored = localStorage.getItem("bridalConceptsUgandaAccount");
          if (!stored) return false;
          const parsed = JSON.parse(stored);
          return Boolean(parsed && parsed.email);
        } catch (error) {
          return false;
        }
      }

      let pendingProtectedPage = null;

      function showPage(pageName, evt) {
        if (pageName === "admin") {
          const isAuthenticated = localStorage.getItem(adminAuthKey) === "true";
          if (!isAuthenticated) {
            openAdminLogin(evt);
            return;
          }
        }

        const protectedPages = [
          "services",
          "rentals",
          "book",
          "questionnaire",
          "locations",
          "messagesInbox",
          "livechat",
        ];

        if (protectedPages.includes(pageName) && !hasClientAccount()) {
          if (evt && evt.preventDefault) evt.preventDefault();
          pendingProtectedPage = pageName;
          const accountMessage = document.getElementById("accountMessage");
          if (accountMessage) {
            accountMessage.textContent =
              "Please create an account first to access our services and booking pages.";
            accountMessage.style.color = "#ffb4a2";
          }
          pageName = "myAccount";
        } else {
          pendingProtectedPage = null;
        }

        document.querySelectorAll(".page").forEach((page) => {
          page.classList.remove("active");
          page.style.display = "none";
        });

        const targetPage = document.getElementById(pageName);
        if (targetPage) {
          targetPage.classList.add("active");
          targetPage.style.display = "block";
        }

        document.querySelectorAll(".nav-links a").forEach((link) => {
          link.classList.remove("active");
          const onclickValue = link.getAttribute("onclick");
          if (
            onclickValue &&
            onclickValue.includes(`showPage('${pageName}')`)
          ) {
            link.classList.add("active");
          }
        });

        if (evt && evt.preventDefault) {
          evt.preventDefault();
        }

        document.getElementById("navLinks").classList.remove("active");
        window.scrollTo(0, 0);
      }

      buildPageNavigation();
      updateAdminNav();
      const inboxStorageKey = "bridalConceptsInboxMessages";
      let currentInboxView = "incoming";

      function getInboxMessages() {
        try {
          const stored = localStorage.getItem(inboxStorageKey);
          if (stored) {
            return JSON.parse(stored);
          }
        } catch (error) {
          console.warn("Unable to load inbox messages", error);
        }

        return [
          {
            id: 1,
            type: "incoming",
            sender: "Moses Kabugo",
            recipient: "You",
            subject: "Wedding décor confirmation",
            body: "Hi! I would love to confirm the floral package for my introduction ceremony.",
            time: "2026-07-05 09:15",
            unread: true,
          },
          {
            id: 2,
            type: "incoming",
            sender: "Nekesa Lydia",
            recipient: "You",
            subject: "Tent availability",
            body: "Please confirm if the 100-seater tent is available for Saturday.",
            time: "2026-07-04 16:40",
            unread: false,
          },
          {
            id: 3,
            type: "outgoing",
            sender: "You",
            recipient: "Diana",
            subject: "Quotation shared",
            body: "I have shared the quotation for the gold and white setup.",
            time: "2026-07-04 10:20",
            unread: false,
          },
        ];
      }

      function saveInboxMessages(messages) {
        localStorage.setItem(inboxStorageKey, JSON.stringify(messages));
      }

      function renderInboxMessages() {
        const messages = getInboxMessages();
        const list = document.getElementById("messagesInboxList");

        if (!list) {
          return;
        }

        const unreadCount = messages.filter(
          (message) => message.type === "incoming" && message.unread,
        ).length;
        const sentCount = messages.filter(
          (message) => message.type === "outgoing",
        ).length;

        document.getElementById("inboxUnreadCount").textContent = unreadCount;
        document.getElementById("inboxSentCount").textContent = sentCount;

        const visibleMessages = messages.filter(
          (message) => message.type === currentInboxView,
        );

        document.querySelectorAll(".message-tab").forEach((button) => {
          button.classList.toggle(
            "active",
            button.getAttribute("data-view") === currentInboxView,
          );
        });

        if (!visibleMessages.length) {
          list.innerHTML = `<div class="empty-inbox">No ${currentInboxView} messages yet.</div>`;
          return;
        }

        list.innerHTML = visibleMessages
          .map((message) => {
            const subtitle =
              currentInboxView === "incoming"
                ? message.sender
                : message.recipient;
            return `
              <div class="inbox-card ${message.unread ? "unread" : ""}" onclick="${
                message.type === "incoming"
                  ? `markInboxMessageRead(${message.id})`
                  : ""
              }">
                <div class="inbox-card-top">
                  <strong>${message.subject}</strong>
                  <small>${message.time}</small>
                </div>
                <div><strong>${currentInboxView === "incoming" ? "From" : "To"}:</strong> ${subtitle}</div>
                <p>${message.body}</p>
              </div>
            `;
          })
          .join("");
      }

      function switchInboxView(view) {
        currentInboxView = view;
        renderInboxMessages();
      }

      function markInboxMessageRead(messageId) {
        const messages = getInboxMessages();
        const target = messages.find((message) => message.id === messageId);
        if (target && target.type === "incoming") {
          target.unread = false;
          saveInboxMessages(messages);
          renderInboxMessages();
        }
      }

      function sendInboxMessage() {
        const recipient = document
          .getElementById("inboxRecipient")
          .value.trim();
        const subject = document.getElementById("inboxSubject").value.trim();
        const body = document.getElementById("inboxBody").value.trim();
        const status = document.getElementById("inboxStatus");

        if (!recipient || !subject || !body) {
          status.textContent =
            "Please complete the recipient, subject, and message fields.";
          status.style.color = "#ffb4a2";
          return;
        }

        const messages = getInboxMessages();
        messages.unshift({
          id: Date.now(),
          type: "outgoing",
          sender: "You",
          recipient,
          subject,
          body,
          time: new Date().toLocaleString(),
          unread: false,
        });

        saveInboxMessages(messages);
        document.getElementById("inboxRecipient").value = "";
        document.getElementById("inboxSubject").value = "";
        document.getElementById("inboxBody").value = "";
        currentInboxView = "outgoing";
        renderInboxMessages();
        status.textContent = "Message sent successfully.";
        status.style.color = "#2baf76";
      }

      function protectGalleryImages() {
        document.querySelectorAll(".gallery-card img").forEach((img) => {
          img.addEventListener("contextmenu", (e) => e.preventDefault());
          img.addEventListener("dragstart", (e) => e.preventDefault());
          img.addEventListener("mousedown", (e) => {
            if (e.button === 2) {
              e.preventDefault();
            }
          });
        });
      }

      protectGalleryImages();
      renderInboxMessages();

      function createAccount() {
        const name = document.getElementById("accountName").value.trim();
        const email = document.getElementById("accountEmail").value.trim();
        const phone = document.getElementById("accountPhone").value.trim();
        const password = document.getElementById("accountPassword").value;
        const confirmPassword = document.getElementById(
          "accountConfirmPassword",
        ).value;
        const message = document.getElementById("accountMessage");

        if (!name || !email || !phone || !password || !confirmPassword) {
          message.textContent =
            "Please complete all fields to create your account.";
          return;
        }

        if (password !== confirmPassword) {
          message.textContent = "Passwords do not match. Please try again.";
          return;
        }

        const account = {
          name,
          email,
          phone,
          password,
          createdAt: new Date().toISOString(),
        };

        localStorage.setItem(
          "bridalConceptsUgandaAccount",
          JSON.stringify(account),
        );
        message.textContent =
          "Account created successfully! You can now use this site to save your event details and continue booking.";
        message.style.color = "#2baf76";

        if (pendingProtectedPage) {
          setTimeout(() => {
            showPage(pendingProtectedPage);
          }, 300);
        }

        document.getElementById("accountName").value = "";
        document.getElementById("accountEmail").value = "";
        document.getElementById("accountPhone").value = "";
        document.getElementById("accountPassword").value = "";
        document.getElementById("accountConfirmPassword").value = "";
      }

      function normalizeClientPhone(phone) {
        const cleaned = (phone || "").toString().replace(/\D/g, "");
        if (!cleaned) return "";
        if (cleaned.startsWith("256")) return cleaned;
        if (cleaned.startsWith("0")) return `256${cleaned.slice(1)}`;
        return cleaned.length === 9 ? `256${cleaned}` : cleaned;
      }

      function showSendStatus(channel, phone) {
        const cleanPhone = normalizeClientPhone(phone);
        const banner = document.getElementById("sendStatusBanner");
        const text = cleanPhone
          ? `Opening ${channel === "whatsapp" ? "WhatsApp" : "SMS"} to ${cleanPhone}`
          : "Please enter a valid phone number before sending.";

        if (banner) {
          banner.textContent = text;
          banner.style.display = "block";
          setTimeout(() => {
            if (banner) banner.style.display = "none";
          }, 3000);
          return;
        }

        const newBanner = document.createElement("div");
        newBanner.id = "sendStatusBanner";
        newBanner.style.cssText =
          "position:fixed;top:12px;left:50%;transform:translateX(-50%);z-index:99999;background:#2baf76;color:#fff;padding:10px 16px;border-radius:999px;font-weight:700;box-shadow:0 8px 20px rgba(0,0,0,.25);max-width:90vw;text-align:center;";
        newBanner.textContent = text;
        document.body.appendChild(newBanner);
        setTimeout(() => {
          if (newBanner.parentNode) newBanner.parentNode.removeChild(newBanner);
        }, 3000);
      }

      function openSmsChannel(message, phone) {
        const cleanPhone = normalizeClientPhone(phone);
        if (!cleanPhone) {
          alert("Please enter a valid client phone number before sending.");
          return;
        }
        showSendStatus("sms", cleanPhone);
        window.location.href = `sms:${cleanPhone}?body=${encodeURIComponent(message)}`;
      }

      function openWhatsAppChannel(message, phone) {
        const cleanPhone = normalizeClientPhone(phone);
        if (!cleanPhone) {
          alert("Please enter a valid client phone number before sending.");
          return;
        }
        showSendStatus("whatsapp", cleanPhone);
        const whatsappUrl = `whatsapp://send?phone=${cleanPhone}&text=${encodeURIComponent(message)}`;
        const fallbackUrl = `https://wa.me/${cleanPhone}?text=${encodeURIComponent(message)}`;
        window.location.href = whatsappUrl;
        window.open(fallbackUrl, "_blank", "noopener,noreferrer");
      }

      function openSmsAndWhatsApp(message, phone) {
        openSmsChannel(message, phone);
        openWhatsAppChannel(message, phone);
      }

      function sendAccountInfoBySmsAndWhatsApp(channel = "sms") {
        const name = document.getElementById("accountName").value.trim();
        const email = document.getElementById("accountEmail").value.trim();
        const phone = document.getElementById("accountPhone").value.trim();
        const password = document.getElementById("accountPassword").value;
        const confirmPassword = document.getElementById(
          "accountConfirmPassword",
        ).value;
        const messageBox = document.getElementById("accountMessage");

        if (!name || !email || !phone) {
          messageBox.textContent =
            "Please enter your name, email, and phone number before sending.";
          messageBox.style.color = "#ffb4a2";
          return;
        }

        const message =
          `📱 Account Information Submission \n\n` +
          `👤 Name: ${name} \n` +
          `📧 Email: ${email} \n` +
          `📞 Phone: ${phone} \n` +
          `🔐 Password: ${password ? "Provided" : "Not provided"} \n` +
          `🔐 Confirm Password: ${confirmPassword ? "Provided" : "Not provided"} \n\n` +
          `Sent from Bridal Concepts Uganda account page.`;

        if (channel === "whatsapp") {
          openWhatsAppChannel(message, phone);
        } else {
          openSmsChannel(message, phone);
        }

        messageBox.textContent = `Your account info has been prepared for ${channel === "whatsapp" ? "WhatsApp" : "SMS"}. Please complete the send there.`;
        messageBox.style.color = "#2baf76";
      }

      function toggleMobileMenu() {
        document.getElementById("navLinks").classList.toggle("active");
      }

      const rentalSelections = {};

      function initRentalPriceDisplays() {
        document.querySelectorAll(".rental-price-select").forEach((select) => {
          if (select.parentElement?.querySelector(".rental-selected-price")) {
            return;
          }

          const display = document.createElement("div");
          display.className = "rental-selected-price empty";
          display.textContent = "Select an option to see the price";
          select.insertAdjacentElement("afterend", display);

          const item = select.dataset.item;
          if (
            !item ||
            select.parentElement?.querySelector(".rental-custom-price")
          ) {
            return;
          }

          const customPriceInput = document.createElement("input");
          customPriceInput.type = "number";
          customPriceInput.min = "0";
          customPriceInput.step = "1000";
          customPriceInput.className = "rental-custom-price";
          customPriceInput.placeholder = "Enter your own price (optional)";
          customPriceInput.setAttribute("aria-label", "Enter your own price");
          customPriceInput.addEventListener("input", () => {
            updateRentalSelectionForItem(item);
          });
          select.insertAdjacentElement("afterend", customPriceInput);
          // Add "Add option" button to allow multiple price selections per item
          const addOptionBtn = document.createElement("button");
          addOptionBtn.type = "button";
          addOptionBtn.className = "add-option-btn";
          addOptionBtn.textContent = "+ Add option";
          addOptionBtn.style.marginLeft = "8px";
          addOptionBtn.addEventListener("click", () => {
            // clone the select and custom input so user can pick another price
            const wrapper = document.createElement("div");
            wrapper.style.display = "flex";
            wrapper.style.alignItems = "center";
            wrapper.style.gap = "8px";

            const clonedSelect = select.cloneNode(true);
            // remove any previously displayed price elements from the clone
            clonedSelect
              .querySelectorAll(".rental-selected-price")
              .forEach((n) => n.remove);

            const clonedCustom = customPriceInput.cloneNode(true);
            clonedCustom.addEventListener("input", () => {
              updateRentalSelectionForItem(item);
            });

            const removeBtn = document.createElement("button");
            removeBtn.type = "button";
            removeBtn.textContent = "Remove";
            removeBtn.style.background = "transparent";
            removeBtn.style.color = "#ffb4a2";
            removeBtn.addEventListener("click", () => {
              wrapper.remove();
              updateRentalSelectionForItem(item);
            });

            clonedSelect.addEventListener("change", () => {
              updateRentalSelectionForItem(item);
            });

            wrapper.appendChild(clonedSelect);
            wrapper.appendChild(clonedCustom);
            wrapper.appendChild(removeBtn);

            // insert wrapper after the original custom input
            customPriceInput.insertAdjacentElement("afterend", wrapper);
          });
          customPriceInput.insertAdjacentElement("afterend", addOptionBtn);
        });
      }

      function updateSelectedPriceDisplay(item) {
        // Handle multiple selects/custom prices for the same item
        const selects = Array.from(
          document.querySelectorAll(
            `.rental-price-select[data-item="${item}"]`,
          ),
        );
        if (!selects.length) return;

        // try to find a display element near the first select
        const display = selects[0].parentElement?.querySelector(
          ".rental-selected-price",
        );
        if (!display) return;

        const entries = [];
        selects.forEach((sel) => {
          const custom = sel.parentElement?.querySelector(
            ".rental-custom-price",
          );
          const selectedOption = sel.options[sel.selectedIndex];
          const customPrice = custom?.value?.trim();
          const price = customPrice
            ? Number(customPrice)
            : Number(selectedOption?.value);
          if (!price) return;
          const baseLabel =
            selectedOption?.dataset.label ||
            selectedOption?.textContent?.trim() ||
            "Option";
          const label = customPrice ? `${baseLabel} • Custom Price` : baseLabel;
          entries.push({ label, price });
        });

        if (!entries.length) {
          display.textContent = "Select an option to see the price";
          display.classList.add("empty");
          display.classList.remove("selected");
          return;
        }

        const total = entries.reduce((s, e) => s + e.price, 0);
        const priceText = new Intl.NumberFormat("en-UG").format(total);
        if (entries.length === 1) {
          display.textContent = `${entries[0].label} • UGX ${new Intl.NumberFormat("en-UG").format(entries[0].price)}`;
        } else {
          display.textContent = `${entries.length} options selected • UGX ${priceText} total`;
        }
        display.classList.remove("empty");
        display.classList.add("selected");
      }

      function toggleRentalCategory(category) {
        document.querySelectorAll(".rental-category").forEach((item) => {
          if (item !== category) {
            item.classList.remove("active");
          }
        });
        category.classList.toggle("active");
      }

      function updateRentalSelectionForItem(item) {
        const selects = Array.from(
          document.querySelectorAll(
            `.rental-price-select[data-item="${item}"]`,
          ),
        );
        const quantityInput = document.querySelector(
          `.rental-quantity-input[data-item="${item}"]`,
        );
        const colorInput = document.querySelector(
          `.rental-color-input[data-item="${item}"]`,
        );

        if (!selects.length) return;

        const entries = [];
        selects.forEach((sel) => {
          const customInput = sel.parentElement?.querySelector(
            ".rental-custom-price",
          );
          const selectedOption = sel.options[sel.selectedIndex];
          const customPrice = customInput?.value?.trim();
          const price = customPrice
            ? Number(customPrice)
            : Number(selectedOption?.value);
          if (!price) return; // skip empty option

          const baseLabel =
            selectedOption?.dataset.label ||
            selectedOption?.textContent?.trim();
          const label = customPrice ? `${baseLabel} • Custom Price` : baseLabel;
          const itemType =
            selectedOption?.dataset?.itemType ||
            selectedOption?.textContent?.trim() ||
            "Not specified";

          entries.push({ label, price, itemType });
        });

        if (!entries.length) {
          delete rentalSelections[item];
          updateSelectedPriceDisplay(item);
          updateRentalSummary();
          return;
        }

        const quantity = quantityInput?.value?.trim() || "1";
        const color = colorInput?.value?.trim() || "Not specified";

        // store as array of choices for this item
        rentalSelections[item] = { choices: entries, quantity, color };
        updateSelectedPriceDisplay(item);
        updateRentalSummary();
      }

      initRentalPriceDisplays();

      function updateRentalSummary() {
        const summaryBox = document.getElementById("rentalSummary");
        // rentalSelections values may be objects with {choices: [...], quantity, color}
        const selectedItems = Object.entries(rentalSelections).map(
          ([key, val]) => ({ key, ...val }),
        );
        const totalBudgetInput = document.getElementById("rentalBudget");

        if (!selectedItems.length) {
          summaryBox.innerHTML = "No rental items selected yet.";
          if (totalBudgetInput) totalBudgetInput.value = "";
          return;
        }

        const totalBudget = selectedItems.reduce((sum, item) => {
          const quantity = Number(item.quantity) || 1;
          // item may have choices array
          if (item.choices && Array.isArray(item.choices)) {
            return (
              sum +
              item.choices.reduce(
                (s, c) => s + Number(c.price || 0) * quantity,
                0,
              )
            );
          }
          return sum;
        }, 0);

        if (totalBudgetInput) {
          totalBudgetInput.value = `UGX ${totalBudget.toLocaleString()} /=`;
        }

        const lines = [];
        selectedItems.forEach((item) => {
          const qtyText = item.quantity ? ` • Qty ${item.quantity}` : "";
          const colorText =
            item.color && item.color !== "Not specified"
              ? ` • Color ${item.color}`
              : "";
          if (item.choices && Array.isArray(item.choices)) {
            item.choices.forEach((choice) => {
              const lineTotal =
                Number(choice.price || 0) * (Number(item.quantity) || 1);
              lines.push(
                `• ${choice.label}${qtyText}${colorText} — UGX ${Number(choice.price).toLocaleString()} /= each • Total UGX ${lineTotal.toLocaleString()} /=`,
              );
            });
          }
        });
        lines.push(
          `<br><strong>Grand Total: UGX ${totalBudget.toLocaleString()} /=</strong>`,
        );
        summaryBox.innerHTML = lines.join("<br>");
      }

      function sendRentalDetailsBySmsAndWhatsApp(channel = "sms") {
        const name = document.getElementById("rentalName").value.trim();
        const phone = document.getElementById("rentalPhone").value.trim();
        const date = document.getElementById("rentalDate").value.trim();
        const venue = document.getElementById("rentalVenue").value.trim();
        const budget = document.getElementById("rentalBudget").value.trim();
        const takingDate = document
          .getElementById("rentalTakingDate")
          .value.trim();
        const returningDate = document
          .getElementById("rentalReturningDate")
          .value.trim();
        const notes = document.getElementById("rentalNotes").value.trim();
        const messageBox = document.getElementById("rentalMessage");

        // Flatten rentalSelections into individual choice entries
        const selectedEntries = [];
        Object.entries(rentalSelections).forEach(([key, val]) => {
          if (val && Array.isArray(val.choices)) {
            val.choices.forEach((choice) => {
              selectedEntries.push({
                itemKey: key,
                label: choice.label,
                price: Number(choice.price || 0),
                quantity: Number(val.quantity || 1),
                color: val.color || "Not specified",
              });
            });
          }
        });

        if (!selectedEntries.length) {
          messageBox.textContent =
            "Please select at least one rental item before sending.";
          messageBox.style.color = "#ffb4a2";
          return;
        }

        const totalBudget = selectedEntries.reduce((sum, item) => {
          return sum + item.price * (Number(item.quantity) || 1);
        }, 0);

        const itemsText = selectedEntries
          .map((item) => {
            const qtyText = item.quantity ? `\n  Qty: ${item.quantity}` : "";
            const colorText =
              item.color && item.color !== "Not specified"
                ? `\n  Color: ${item.color}`
                : "";
            const lineTotal = item.price * (Number(item.quantity) || 1);
            return `• ${item.label} — UGX ${item.price.toLocaleString()} /= each • Total UGX ${lineTotal.toLocaleString()} /= ${qtyText}${colorText}`;
          })
          .join("\n");

        const message =
          `🪑 Decoration Rental Request\n\n` +
          `👤 Name: ${name || "Not provided"}\n` +
          `📱 WhatsApp: ${phone || "Not provided"}\n` +
          `📅 Event Date: ${date || "Not provided"}\n` +
          `📍 Venue: ${venue || "Not provided"}\n` +
          `💰 Total Budget: ${budget || `UGX ${totalBudget.toLocaleString()} /=`}\n` +
          `📅 Taking Date: ${takingDate || "Not provided"}\n` +
          `📅 Returning Date: ${returningDate || "Not provided"}\n\n` +
          `🛍️ Selected Items:\n${itemsText}\n\n` +
          `📝 Notes:\n${notes || "No additional notes"}\n\n` +
          `Sent from Bridal Concepts Uganda rental items page.`;

        if (channel === "whatsapp") {
          openWhatsAppChannel(message, phone);
        } else {
          openSmsChannel(message, phone);
        }

        messageBox.textContent = `Your rental request has been prepared for ${channel === "whatsapp" ? "WhatsApp" : "SMS"}. Please send it there.`;
        messageBox.style.color = "#2baf76";
      }

      function sendRentalDetailsByEmail() {
        const name = document.getElementById("rentalName").value.trim();
        const phone = document.getElementById("rentalPhone").value.trim();
        const date = document.getElementById("rentalDate").value.trim();
        const venue = document.getElementById("rentalVenue").value.trim();
        const budget = document.getElementById("rentalBudget").value.trim();
        const takingDate = document
          .getElementById("rentalTakingDate")
          .value.trim();
        const returningDate = document
          .getElementById("rentalReturningDate")
          .value.trim();
        const notes = document.getElementById("rentalNotes").value.trim();
        const messageBox = document.getElementById("rentalMessage");

        // Flatten rentalSelections into individual choice entries for email
        const selectedEntries = [];
        Object.entries(rentalSelections).forEach(([key, val]) => {
          if (val && Array.isArray(val.choices)) {
            val.choices.forEach((choice) => {
              selectedEntries.push({
                itemKey: key,
                label: choice.label,
                price: Number(choice.price || 0),
                quantity: Number(val.quantity || 1),
                color: val.color || "Not specified",
              });
            });
          }
        });

        if (!selectedEntries.length) {
          messageBox.textContent =
            "Please select at least one rental item before sending.";
          messageBox.style.color = "#ffb4a2";
          return;
        }

        const totalBudget = selectedEntries.reduce((sum, item) => {
          return sum + item.price * (Number(item.quantity) || 1);
        }, 0);

        const itemsText = selectedEntries
          .map((item) => {
            const qtyText = item.quantity ? `\n  Qty: ${item.quantity}` : "";
            const colorText =
              item.color && item.color !== "Not specified"
                ? `\n  Color: ${item.color}`
                : "";
            const lineTotal = item.price * (Number(item.quantity) || 1);
            return `• ${item.label} — UGX ${item.price.toLocaleString()} /= each • Total UGX ${lineTotal.toLocaleString()} /= ${qtyText}${colorText}`;
          })
          .join("\n");

        const subject = encodeURIComponent("Decoration Rental Request");
        const body = encodeURIComponent(
          `Name: ${name || "Not provided"}\n` +
            `WhatsApp: ${phone || "Not provided"}\n` +
            `Event Date: ${date || "Not provided"}\n` +
            `Venue: ${venue || "Not provided"}\n` +
            `Total Budget: ${budget || `UGX ${totalBudget.toLocaleString()} /=`}\n` +
            `Taking Date: ${takingDate || "Not provided"}\n` +
            `Returning Date: ${returningDate || "Not provided"}\n\n` +
            `Selected Items:\n${itemsText}\n\n` +
            `Notes:\n${notes || "No additional notes"}\n\n` +
            `Sent from Bridal Concepts Uganda rental items page.`,
        );

        window.open(
          `https://mail.google.com/mail/?view=cm&fs=1&to=mkabugo6@gmail.com&su=${subject}&body=${body}`,
          "_blank",
        );

        messageBox.textContent =
          "Your rental request has been prepared for Gmail. Please send it there.";
        messageBox.style.color = "#2baf76";
      }

      function calculateDistance() {
        const addressInput = document.getElementById("venueAddress");
        const display = document.getElementById("venueDistanceDisplay");
        const hiddenDistance = document.getElementById("venueDistance");
        const address = addressInput?.value?.trim();

        if (!address || !window.google?.maps?.DistanceMatrixService) {
          if (display) {
            display.value =
              address && window.google
                ? "Waiting for Maps..."
                : "Enter address for distance lookup";
          }
          if (hiddenDistance) hiddenDistance.value = "";
          return;
        }

        const service = new google.maps.DistanceMatrixService();
        service.getDistanceMatrix(
          {
            origins: ["Equatorial Mall, Kampala"],
            destinations: [address],
            travelMode: google.maps.TravelMode.DRIVING,
            unitSystem: google.maps.UnitSystem.METRIC,
            avoidTolls: false,
          },
          (response, status) => {
            if (
              status !== "OK" ||
              !response.rows ||
              !response.rows[0].elements ||
              !response.rows[0].elements[0]
            ) {
              display.value = "Could not calculate distance";
              if (hiddenDistance) hiddenDistance.value = "";
              return;
            }

            const element = response.rows[0].elements[0];
            if (element.status !== "OK") {
              display.value = "Address not found";
              if (hiddenDistance) hiddenDistance.value = "";
              return;
            }

            const distanceText = element.distance.text;
            display.value = distanceText;
            if (hiddenDistance) hiddenDistance.value = distanceText;
          },
        );
      }

      function initDistanceEstimator() {
        const addressInput = document.getElementById("venueAddress");
        if (!addressInput || !window.google?.maps?.places) return;
        const autocomplete = new google.maps.places.Autocomplete(addressInput, {
          componentRestrictions: { country: "UG" },
        });
        autocomplete.addListener("place_changed", calculateDistance);
      }

      // Pricing Toggle
      function togglePricing(header) {
        const card = header.parentElement;
        card.classList.toggle("expanded");
      }

      // Book Package from Services Page
      function bookPackage(eventType, classType, tier, price) {
        showPage("book");
        document.getElementById("eventTypeSelect").value = eventType;
        updatePackages();

        // Set class
        document
          .querySelectorAll(".package-tab")
          .forEach((tab) => tab.classList.remove("active"));
        document.querySelectorAll(".package-tab").forEach((tab) => {
          if (tab.textContent.toLowerCase().includes(classType)) {
            tab.classList.add("active");
          }
        });
        document.getElementById("selectedClass").value = classType;
        renderPackages();

        // Select package
        setTimeout(() => {
          document.querySelectorAll(".package-card").forEach((card) => {
            if (card.dataset.tier === tier) {
              card.click();
            }
          });
        }, 100);

        document.getElementById("packagePrice").value = price;

        return false;
      }

      function selectService(serviceType) {
        showPage("book");
        document.getElementById("eventTypeSelect").value = serviceType;
        updatePackages();
        return false;
      }

      // Pricing Data
      const exchangeRateUGXtoUSD = 3700;
      const pricingData = {
        wedding: {
          basic: { basic: 3000000, standard: 5000000, premium: 10000000 },
          middle: { basic: 5000000, standard: 7000000, premium: 10000000 },
          first: { basic: 10000000, standard: 35000000, premium: 100000000 },
        },
        introduction: {
          basic: { basic: 2500000, standard: 3000000, premium: 5000000 },
          middle: { basic: 5000000, standard: 6500000, premium: 10000000 },
          first: { basic: 10000000, standard: 15000000, premium: 50000000 },
        },
        kukyala: {
          basic: { basic: 500000, standard: 1000000, premium: 2000000 },
          middle: { basic: 2000000, standard: 3000000, premium: 4000000 },
          first: { basic: 4000000, standard: 6000000, premium: 10000000 },
        },
        birthday: {
          basic: { basic: 500000, standard: 1000000, premium: 2000000 },
          middle: { basic: 2000000, standard: 3000000, premium: 4000000 },
          first: { basic: 4000000, standard: 6000000, premium: 10000000 },
        },
        "bridal-shower": {
          basic: { basic: 300000, standard: 500000, premium: 1000000 },
          middle: { basic: 1000000, standard: 2000000, premium: 2500000 },
          first: { basic: 3000000, standard: 3700000, premium: 5000000 },
        },
        "baby-shower": {
          basic: { basic: 300000, standard: 500000, premium: 1000000 },
          middle: { basic: 1000000, standard: 2000000, premium: 2500000 },
          first: { basic: 3000000, standard: 3700000, premium: 5000000 },
        },
        kuhingira: {
          basic: { basic: 300000, standard: 500000, premium: 1000000 },
          middle: { basic: 1000000, standard: 2000000, premium: 2500000 },
          first: { basic: 3000000, standard: 3700000, premium: 5000000 },
        },
      };

      const servicePricingData = {
        wedding: {
          Lighting: 4000,
          "Table Setup": 7000,
          Backdrop: 8500,
          "Photo Booth": 6500,
          "Walkway/Aisle": 5000,
          "Tent Decoration": 8000,
          "Floor Dressing": 5500,
          Other: 4500,
        },
        introduction: {
          Lighting: 3000,
          "Table Setup": 6000,
          Backdrop: 7000,
          "Photo Booth": 5500,
          "Walkway/Aisle": 4200,
          "Tent Decoration": 6800,
          "Floor Dressing": 4800,
          Other: 3800,
        },
        kukyala: {
          Lighting: 2800,
          "Table Setup": 5200,
          Backdrop: 6200,
          "Photo Booth": 5200,
          "Walkway/Aisle": 4300,
          "Tent Decoration": 6500,
          "Floor Dressing": 4500,
          Other: 3600,
        },
        birthday: {
          Lighting: 2600,
          "Table Setup": 5000,
          Backdrop: 6000,
          "Photo Booth": 5100,
          "Walkway/Aisle": 4200,
          "Tent Decoration": 6200,
          "Floor Dressing": 4400,
          Other: 3400,
        },
        "bridal-shower": {
          Lighting: 2400,
          "Table Setup": 4700,
          Backdrop: 5600,
          "Photo Booth": 4800,
          "Walkway/Aisle": 4000,
          "Tent Decoration": 6000,
          "Floor Dressing": 4200,
          Other: 3200,
        },
        "baby-shower": {
          Lighting: 2200,
          "Table Setup": 4500,
          Backdrop: 5400,
          "Photo Booth": 4600,
          "Walkway/Aisle": 3900,
          "Tent Decoration": 5800,
          "Floor Dressing": 4100,
          Other: 3000,
        },
        kuhingira: {
          Lighting: 2600,
          "Table Setup": 4800,
          Backdrop: 5800,
          "Photo Booth": 4900,
          "Walkway/Aisle": 4100,
          "Tent Decoration": 6100,
          "Floor Dressing": 4300,
          Other: 3300,
        },
        other: {
          Lighting: 2500,
          "Table Setup": 5200,
          Backdrop: 6000,
          "Photo Booth": 5000,
          "Walkway/Aisle": 4200,
          "Tent Decoration": 6200,
          "Floor Dressing": 4400,
          Other: 3500,
        },
      };

      function updatePackages() {
        const eventType = document.getElementById("eventTypeSelect").value;
        const section = document.getElementById("packageSection");
        const estimateContainer = document.getElementById(
          "packageEstimateContainer",
        );

        if (!eventType || eventType === "other") {
          section.style.display = "none";
          estimateContainer.style.display = "none";
          return;
        }

        section.style.display = "block";
        if (eventType === "wedding" || eventType === "introduction") {
          estimateContainer.style.display = "block";
          updateEventEstimate();
          const guestCountInput = document.getElementById("guestCount");
          if (eventType === "wedding") {
            guestCountInput.min = 50;
            guestCountInput.max = 2000;
            guestCountInput.placeholder = "Enter guests (50 - 2000)";
          } else if (eventType === "introduction") {
            guestCountInput.min = 50;
            guestCountInput.max = 1000;
            guestCountInput.placeholder = "Enter guests (50 - 1000)";
          } else {
            guestCountInput.min = 1;
            guestCountInput.max = 2000;
            guestCountInput.placeholder = "Estimated guests";
          }
        } else {
          estimateContainer.style.display = "none";
          const guestCountInput = document.getElementById("guestCount");
          guestCountInput.min = 1;
          guestCountInput.max = 2000;
          guestCountInput.placeholder = "Estimated guests";
        }

        renderPackages();
        updateServiceCosts();
      }

      function setPackageClass(classType, evt) {
        document
          .querySelectorAll(".package-tab")
          .forEach((tab) => tab.classList.remove("active"));
        if (evt && evt.target) {
          evt.target.classList.add("active");
        }
        document.getElementById("selectedClass").value = classType;
        renderPackages();
      }

      const weddingGuestPricing = {
        basic: { basic: 30000, standard: 32000, premium: 35000 },
        middle: { basic: 35000, standard: 40000, premium: 45000 },
        first: { basic: 45000, standard: 48000, premium: 50000 },
      };

      const introductionGuestPricing = {
        basic: { basic: 3000, standard: 5000, premium: 8000 },
        middle: { basic: 10000, standard: 20000, premium: 30000 },
        first: { basic: 35000, standard: 45000, premium: 50000 },
      };

      function updateEventEstimate() {
        const eventType = document.getElementById("eventTypeSelect").value;
        if (eventType !== "wedding" && eventType !== "introduction") {
          return;
        }

        const minGuests = eventType === "wedding" ? 50 : 50;
        const maxGuests = eventType === "wedding" ? 2000 : 1000;
        const guestCount = Math.min(
          maxGuests,
          Math.max(
            minGuests,
            Number(document.getElementById("guestCount").value) || minGuests,
          ),
        );

        const selectedClass = document.getElementById("selectedClass").value;
        const selectedPackage =
          document.getElementById("selectedPackage").value;
        const pricingMap =
          eventType === "wedding"
            ? weddingGuestPricing
            : introductionGuestPricing;
        const packageRate =
          pricingMap[selectedClass]?.[selectedPackage] ||
          pricingMap[selectedClass]?.basic ||
          (eventType === "wedding" ? 30000 : 3000);

        const total = guestCount * packageRate;
        const serviceTotal = Number(
          document.getElementById("serviceCostTotal").value || 0,
        );
        const grandTotal = total + serviceTotal;

        document.getElementById("packagePrice").value = grandTotal;
        document.getElementById("packageEstimate").textContent =
          `Estimated Total for ${guestCount} guests: UGX ${new Intl.NumberFormat("en-UG").format(grandTotal)} (${new Intl.NumberFormat(
            "en-US",
            {
              style: "currency",
              currency: "USD",
              minimumFractionDigits: 0,
              maximumFractionDigits: 0,
            },
          ).format(Math.ceil(grandTotal / exchangeRateUGXtoUSD))})` +
          (serviceTotal > 0
            ? ` (${new Intl.NumberFormat("en-UG").format(total)} package` +
              (serviceTotal > 0
                ? ` + ${new Intl.NumberFormat("en-UG").format(serviceTotal)} services`
                : "") +
              `)`
            : "");
      }

      function renderPackages() {
        const eventType = document.getElementById("eventTypeSelect").value;
        const classType = document.getElementById("selectedClass").value;

        if (!eventType || !pricingData[eventType]) return;

        const prices = pricingData[eventType][classType];
        const container = document.getElementById("packageCards");
        container.innerHTML = "";

        const features = {
          basic: ["Essential setup", "Standard florals", "Basic lighting"],
          standard: [
            "Enhanced setup",
            "Premium florals",
            "Advanced lighting",
            "Coordinator",
          ],
          premium: [
            "Luxury setup",
            "Exquisite florals",
            "Premium effects",
            "Design team",
            "Priority support",
          ],
        };

        Object.entries(prices).forEach(([tier, price]) => {
          const card = document.createElement("div");
          card.className = "package-card";
          card.dataset.tier = tier;
          card.onclick = () => selectPackage(tier, price, card);

          const formattedPrice = new Intl.NumberFormat("en-UG").format(price);
          const formattedPriceUSD = new Intl.NumberFormat("en-US", {
            style: "currency",
            currency: "USD",
            minimumFractionDigits: 0,
            maximumFractionDigits: 0,
          }).format(Math.ceil(price / exchangeRateUGXtoUSD));
          let priceText = `UGX ${formattedPrice} (${formattedPriceUSD})`;

          if (eventType === "wedding" || eventType === "introduction") {
            priceText +=
              " — Final total depends on guest count and selected services.";
          }

          card.innerHTML = `
                    <div class="package-tier-name">${tier}</div>
                    <div class="package-price">${priceText}</div>
                    <ul style="list-style: none; font-size: 0.85rem; color: rgba(255,255,255,0.7); text-align: left; padding: 0;">
                        ${features[tier].map((f) => `<li style="margin: 0.3rem 0;">✓ ${f}</li>`).join("")}
                    </ul>
                `;

          container.appendChild(card);
        });
      }

      function getSelectedServices() {
        return Array.from(
          document.querySelectorAll('input[name="selectedServices"]:checked'),
        ).map((input) => input.value);
      }

      function getSelectedTransportDistance() {
        return document.getElementById("transportDistance")?.value || "0-10";
      }

      function getSelectedVehicleType() {
        return document.getElementById("vehicleType")?.value || "small-car";
      }

      const transportDistanceRates = {
        "small-car": {
          "0-10": 80000,
          "10-30": 140000,
          "30-60": 220000,
          "60-plus": 320000,
        },
        canta: {
          "0-10": 150000,
          "10-30": 230000,
          "30-60": 340000,
          "60-plus": 480000,
        },
        fuso: {
          "0-10": 220000,
          "10-30": 320000,
          "30-60": 460000,
          "60-plus": 640000,
        },
      };

      const driverLabourRates = {
        "small-car": 30000,
        canta: 50000,
        fuso: 80000,
      };

      function getTransportCost() {
        return 0;
      }

      function getSelectedServiceTotals(guestCount) {
        const eventType =
          document.getElementById("eventTypeSelect").value || "other";
        const pricing =
          servicePricingData[eventType] || servicePricingData.other;
        return getSelectedServices().map((service) => {
          const rate = pricing[service] || pricing.Other || 3500;
          return {
            name: service,
            rate,
            total: Math.max(guestCount, 1) * rate,
          };
        });
      }

      function updateServiceCosts() {
        const guestCount = Math.max(
          1,
          Number(document.getElementById("guestCount").value) || 1,
        );
        const serviceTotals = getSelectedServiceTotals(guestCount);
        const transportTotal = 0;
        const summary = document.getElementById("serviceCostSummary");
        const list = document.getElementById("serviceCostList");
        const selectedServicesInput = document.getElementById(
          "selectedServicesList",
        );
        const serviceCostInput = document.getElementById("serviceCostTotal");
        const transportCostInput =
          document.getElementById("transportCostTotal");

        const hasDetails = serviceTotals.length > 0;
        summary.style.display = hasDetails ? "block" : "none";

        let totalCost = 0;
        const lines = serviceTotals.map((item) => {
          totalCost += item.total;
          const usdItem = new Intl.NumberFormat("en-US", {
            style: "currency",
            currency: "USD",
            minimumFractionDigits: 0,
            maximumFractionDigits: 0,
          }).format(Math.ceil(item.total / exchangeRateUGXtoUSD));
          return `
              <div class="service-cost-item">
                <span>${item.name}</span>
                <strong>UGX ${new Intl.NumberFormat("en-UG").format(item.total)} / ${usdItem}</strong>
              </div>
            `;
        });

        list.innerHTML = lines.join("");
        selectedServicesInput.value = serviceTotals
          .map((item) => item.name)
          .join(", ");
        serviceCostInput.value = serviceTotals.reduce(
          (sum, item) => sum + item.total,
          0,
        );
        transportCostInput.value = transportTotal;
        updateEventEstimate();
      }

      function selectPackage(tier, price, element) {
        document
          .querySelectorAll(".package-card")
          .forEach((card) => card.classList.remove("selected"));
        element.classList.add("selected");
        document.getElementById("selectedPackage").value = tier;

        const selectedEvent = document.getElementById("eventTypeSelect").value;
        if (selectedEvent === "wedding" || selectedEvent === "introduction") {
          updateEventEstimate();
        } else {
          document.getElementById("packagePrice").value = price;
        }
      }

      function buildBookingMessage(formData) {
        let message = "🎉 NEW EVENT BOOKING REQUEST 🎉\n\n";

        message += "=== CLIENT DETAILS ===\n";
        message += `👤 Name: ${formData.get("fullname")}\n`;
        message += `📞 Phone: ${formData.get("phone")}\n`;
        message += `📧 Email: ${formData.get("email")}\n\n`;

        message += "=== EVENT DETAILS ===\n";
        message += `🎊 Event: ${formData.get("eventType")}\n`;
        const selectedServices = formData.getAll("selectedServices");
        if (selectedServices.length) {
          const servicesTotal = Number(formData.get("serviceCostTotal") || 0);
          const servicesTotalUSD = new Intl.NumberFormat("en-US", {
            style: "currency",
            currency: "USD",
            minimumFractionDigits: 0,
            maximumFractionDigits: 0,
          }).format(Math.ceil(servicesTotal / exchangeRateUGXtoUSD));
          message += `🛠️ Services: ${selectedServices.join(", ")}\n`;
          message += `💼 Services Total: UGX ${new Intl.NumberFormat("en-UG").format(servicesTotal)} / ${servicesTotalUSD}\n`;
        }

        const venueDistance =
          formData.get("venueDistance") ||
          formData.get("venueDistanceDisplay") ||
          "";
        if (venueDistance) {
          message += `🛣️ Distance from Equatorial Mall: ${venueDistance}\n`;
        }

        if (formData.get("eventType") === "introduction") {
          message += `🌼 Greeting: Warm congratulations on your introduction ceremony! We look forward to making your Kwanjula unforgettable.\n`;
        }
        message += `🎨 Preferred Color: ${formData.get("themeColor") || "Not selected"}\n`;
        message += `✨ Accent Color: ${formData.get("accentColor") || "Not selected"}\n\n`;

        if (formData.get("selectedPackage")) {
          const className =
            formData.get("selectedClass").charAt(0).toUpperCase() +
            formData.get("selectedClass").slice(1);
          const tier =
            formData.get("selectedPackage").charAt(0).toUpperCase() +
            formData.get("selectedPackage").slice(1);
          const totalPrice = Number(formData.get("packagePrice") || 0);
          const totalPriceUSD = new Intl.NumberFormat("en-US", {
            style: "currency",
            currency: "USD",
            minimumFractionDigits: 0,
            maximumFractionDigits: 0,
          }).format(Math.ceil(totalPrice / exchangeRateUGXtoUSD));
          message += `💎 Package: ${className} Class - ${tier}\n`;
          message += `👥 Guest count: ${formData.get("guestCount")}\n`;
          message += `💵 Estimated Total: UGX ${new Intl.NumberFormat("en-UG").format(totalPrice)} / ${totalPriceUSD}\n\n`;
        }

        message += "=== VENUE DETAILS ===\n";
        message += `📅 Date: ${formData.get("eventDate")}\n`;
        message += `⏰ Time: ${formData.get("eventTime")}\n`;
        message += `🏛️ Venue Type: ${formData.get("venueType")}\n`;
        message += `👥 Guests: ${formData.get("guestCount")}\n`;
        message += `🏟️ Venue Name: ${formData.get("venueName") || "Not specified"}\n`;
        message += `📍 District: ${formData.get("district") || "Not specified"}\n`;
        message += `📌 City/Area: ${formData.get("cityArea") || "Not specified"}\n`;
        message += `📍 Full Address: ${formData.get("fullAddress") || "Not specified"}\n`;
        message += `👤 Venue Contact: ${formData.get("venueContactPerson") || "Not specified"}\n`;
        message += `📞 Venue Phone: ${formData.get("venueContactPhone") || "Not specified"}\n`;
        message += `📎 Alt Contact: ${formData.get("venueAltContact") || "None"}\n\n`;
        message += `📝 Details: ${formData.get("details") || "None"}\n\n`;
        message += "Sent from Bridal Concepts Uganda Website";
        return message;
      }

      function submitBookingBySms(e) {
        e.preventDefault();
        const form = document.getElementById("bookingForm");
        const formData = new FormData(form);
        const message = buildBookingMessage(formData);
        const recipientPhone =
          document.getElementById("bookingRecipientPhone")?.value.trim() ||
          formData.get("phone") ||
          "";
        openSmsChannel(message, recipientPhone);
      }

      function submitBookingByWhatsApp(e) {
        e.preventDefault();
        const form = document.getElementById("bookingForm");
        const formData = new FormData(form);
        const message = buildBookingMessage(formData);
        const recipientPhone =
          document.getElementById("bookingRecipientPhone")?.value.trim() ||
          formData.get("phone") ||
          "";
        openWhatsAppChannel(message, recipientPhone);
      }

      function buildQuestionnaireMessage(formData) {
        let message = "📝 EVENT QUESTIONNAIRE SUBMISSION 📝\n\n";

        message += `👤 Name: ${formData.get("clientName")}\n`;
        message += `📞 Phone: ${formData.get("clientPhone")}\n`;
        message += `📧 Email: ${formData.get("clientEmail")}\n`;
        message += `🎊 Event Type: ${formData.get("eventTypeQ")}\n`;
        message += `📅 Event Date: ${formData.get("eventDateQ")}\n`;
        message += `⏰ Event Time: ${formData.get("eventTimeQ")}\n`;
        message += `🏛️ Venue Name: ${formData.get("venueNameQ")}\n`;
        message += `📍 District / Area: ${formData.get("venueAreaQ")}\n`;
        message += `👥 Guest Count: ${formData.get("guestCountQ")}\n`;
        message += `💰 Estimated Budget: ${formData.get("budgetRange") || "Not provided"}\n`;
        message += `🎨 Theme / Style: ${formData.get("themeStyle") || "Not provided"}\n`;
        message += `🎨 Preferred Colors: ${formData.get("preferredColors") || "Not provided"}\n`;
        message += `🌟 Event Focus: ${formData.get("eventFocus") || "Not provided"}\n`;
        message += `✨ Key Elements: ${formData.get("keyElements") || "Not provided"}\n`;
        message += `🌺 Floral Preference: ${formData.get("floralPreference") || "Not provided"}\n`;
        message += `💡 Lighting Preference: ${formData.get("lightingPreference") || "Not provided"}\n`;
        message += `🎧 Audio / Entertainment: ${formData.get("audioNeeds") || "Not provided"}\n`;
        message += `🛠️ Setup Time: ${formData.get("setupTime") || "Not provided"}\n`;
        message += `🚪 Guest Arrival Time: ${formData.get("arrivalTime") || "Not provided"}\n`;
        message += `🧭 Traditions / Customs: ${formData.get("traditions") || "Not provided"}\n`;
        message += `📌 Special Requests: ${formData.get("specialRequests") || "Not provided"}\n`;
        message += `📝 Additional Notes: ${formData.get("extraNotes") || "None"}\n\n`;
        message += "Sent from Bridal Concepts Uganda Website";
        return message;
      }

      function submitQuestionnaireBySms(e) {
        e.preventDefault();
        const form = document.getElementById("questionnaireForm");
        const formData = new FormData(form);
        const message = buildQuestionnaireMessage(formData);
        const recipientPhone =
          document
            .getElementById("questionnaireRecipientPhone")
            ?.value.trim() ||
          formData.get("clientPhone") ||
          "";
        openSmsChannel(message, recipientPhone);
      }

      function submitQuestionnaireByWhatsApp(e) {
        e.preventDefault();
        const form = document.getElementById("questionnaireForm");
        const formData = new FormData(form);
        const message = buildQuestionnaireMessage(formData);
        const recipientPhone =
          document
            .getElementById("questionnaireRecipientPhone")
            ?.value.trim() ||
          formData.get("clientPhone") ||
          "";
        openWhatsAppChannel(message, recipientPhone);
      }

      document.querySelector('[name="eventDate"]').min = new Date()
        .toISOString()
        .split("T")[0];

      const themeColorInput = document.getElementById("themeColor");
      const selectedColorValue = document.getElementById("selectedColorValue");
      const accentColorInput = document.getElementById("accentColor");
      const selectedAccentValue = document.getElementById(
        "selectedAccentValue",
      );

      if (themeColorInput && selectedColorValue) {
        selectedColorValue.textContent = themeColorInput.value.toUpperCase();
        themeColorInput.addEventListener("input", () => {
          selectedColorValue.textContent = themeColorInput.value.toUpperCase();
        });
      }

      if (accentColorInput && selectedAccentValue) {
        selectedAccentValue.textContent = accentColorInput.value.toUpperCase();
        accentColorInput.addEventListener("input", () => {
          selectedAccentValue.textContent =
            accentColorInput.value.toUpperCase();
        });
      }

      const otherServiceCheckbox = document.getElementById(
        "otherServiceCheckbox",
      );
      const otherServiceDetails = document.getElementById(
        "otherServiceDetails",
      );

      if (otherServiceCheckbox && otherServiceDetails) {
        const toggleOtherDetails = () => {
          otherServiceDetails.style.display = otherServiceCheckbox.checked
            ? "block"
            : "none";
        };

        otherServiceCheckbox.addEventListener("change", toggleOtherDetails);
        toggleOtherDetails();
      }

      // PDF Generation Function
      function downloadBookingPDF(formElement) {
        const formData = new FormData(formElement);
        const clientName = formData.get("fullname") || "Booking";
        const eventDate = formData.get("eventDate") || "";

        let content = `
          <div style="font-family: Arial, sans-serif; padding: 20px; max-width: 800px; margin: 0 auto;">
            <h1 style="text-align: center; color: #2baf76; border-bottom: 3px solid #2baf76; padding-bottom: 15px;">
              🎉 BRIDAL CONCEPTS UGANDA 🎉
            </h1>
            <h2 style="text-align: center; color: #b7f2d2; margin: 20px 0;">EVENT BOOKING FORM</h2>
            
            <h3 style="color: #2baf76; border-bottom: 2px solid #2baf76; padding-bottom: 10px; margin-top: 25px;">CLIENT DETAILS</h3>
            <table style="width: 100%; border-collapse: collapse;">
              <tr><td style="padding: 8px; font-weight: bold; width: 30%;">Name:</td><td style="padding: 8px;">${formData.get("fullname") || "N/A"}</td></tr>
              <tr><td style="padding: 8px; font-weight: bold;">Phone:</td><td style="padding: 8px;">${formData.get("phone") || "N/A"}</td></tr>
              <tr><td style="padding: 8px; font-weight: bold;">Email:</td><td style="padding: 8px;">${formData.get("email") || "N/A"}</td></tr>
            </table>
            
            <h3 style="color: #2baf76; border-bottom: 2px solid #2baf76; padding-bottom: 10px; margin-top: 25px;">EVENT DETAILS</h3>
            <table style="width: 100%; border-collapse: collapse;">
              <tr><td style="padding: 8px; font-weight: bold; width: 30%;">Event Type:</td><td style="padding: 8px;">${formData.get("eventType") || "N/A"}</td></tr>
              <tr><td style="padding: 8px; font-weight: bold;">Event Date:</td><td style="padding: 8px;">${eventDate}</td></tr>
              <tr><td style="padding: 8px; font-weight: bold;">Event Time:</td><td style="padding: 8px;">${formData.get("eventTime") || "N/A"}</td></tr>
              <tr><td style="padding: 8px; font-weight: bold;">Guest Count:</td><td style="padding: 8px;">${formData.get("guestCount") || "N/A"}</td></tr>
            </table>
            
            <h3 style="color: #2baf76; border-bottom: 2px solid #2baf76; padding-bottom: 10px; margin-top: 25px;">VENUE DETAILS</h3>
            <table style="width: 100%; border-collapse: collapse;">
              <tr><td style="padding: 8px; font-weight: bold; width: 30%;">Venue Type:</td><td style="padding: 8px;">${formData.get("venueType") || "N/A"}</td></tr>
              <tr><td style="padding: 8px; font-weight: bold;">Venue Name:</td><td style="padding: 8px;">${formData.get("venueName") || "N/A"}</td></tr>
              <tr><td style="padding: 8px; font-weight: bold;">District:</td><td style="padding: 8px;">${formData.get("district") || "N/A"}</td></tr>
              <tr><td style="padding: 8px; font-weight: bold;">City/Area:</td><td style="padding: 8px;">${formData.get("cityArea") || "N/A"}</td></tr>
              <tr><td style="padding: 8px; font-weight: bold;">Full Address:</td><td style="padding: 8px;">${formData.get("fullAddress") || "N/A"}</td></tr>
            </table>
            
            <h3 style="color: #2baf76; border-bottom: 2px solid #2baf76; padding-bottom: 10px; margin-top: 25px;">DESIGN PREFERENCES</h3>
            <table style="width: 100%; border-collapse: collapse;">
              <tr><td style="padding: 8px; font-weight: bold; width: 30%;">Preferred Color:</td><td style="padding: 8px;">${formData.get("themeColor") || "Not Selected"}</td></tr>
              <tr><td style="padding: 8px; font-weight: bold;">Accent Color:</td><td style="padding: 8px;">${formData.get("accentColor") || "Not Selected"}</td></tr>
            </table>
            
            ${
              formData.get("selectedPackage")
                ? `
              <h3 style="color: #2baf76; border-bottom: 2px solid #2baf76; padding-bottom: 10px; margin-top: 25px;">SELECTED PACKAGE</h3>
              <table style="width: 100%; border-collapse: collapse;">
                <tr>
                  <td style="padding: 8px; font-weight: bold; width: 30%;">Class:</td>
                  <td style="padding: 8px; text-transform: capitalize;">${formData.get("selectedClass")}</td>
                </tr>
                <tr>
                  <td style="padding: 8px; font-weight: bold;">Tier:</td>
                  <td style="padding: 8px; text-transform: capitalize;">${formData.get("selectedPackage")}</td>
                </tr>
                <tr>
                  <td style="padding: 8px; font-weight: bold;">Estimated Total:</td>
                  <td style="padding: 8px; color: #2baf76; font-weight: bold;">UGX ${new Intl.NumberFormat("en-UG").format(Number(formData.get("packagePrice") || 0))}</td>
                </tr>
              </table>
            `
                : ""
            }
            
            <h3 style="color: #2baf76; border-bottom: 2px solid #2baf76; padding-bottom: 10px; margin-top: 25px;">SPECIAL REQUESTS</h3>
            <p style="padding: 8px; background: #f9f9f9; border-left: 4px solid #2baf76;">
              ${formData.get("details") || "No special requests"}
            </p>
            
            <div style="margin-top: 40px; padding-top: 20px; border-top: 2px solid #2baf76; text-align: center; color: #b7f2d2;">
              <p><strong>Contact Us:</strong></p>
              <p>📞 Phone: 0747378298 / 0751215607</p>
              <p>📱 WhatsApp: +256 751 215 607</p>
              <p>✉️ Email: bridalconceptsuganda@gmail.com</p>
              <p style="margin-top: 15px; font-size: 12px; color: #999;">
                Generated on: ${new Date().toLocaleDateString("en-UG")}<br>
                Luxury . Style . Perfection
              </p>
            </div>
          </div>
        `;

        const element = document.createElement("div");
        element.innerHTML = content;

        const options = {
          margin: 10,
          filename: `Booking_${clientName}_${eventDate}.pdf`,
          image: { type: "jpeg", quality: 0.98 },
          html2canvas: { scale: 2, backgroundColor: "#ffffff" },
          jsPDF: { orientation: "portrait", unit: "mm", format: "a4" },
        };

        html2pdf().set(options).from(element).save();
      }

      function downloadTermsPDF() {
        const termsSection = document.getElementById("termsSection");
        if (!termsSection) return;

        const clone = termsSection.cloneNode(true);
        clone.style.background = "#111";
        clone.style.color = "#fff";
        clone.style.padding = "40px";
        clone.style.maxWidth = "900px";
        clone.style.border = "none";

        clone.querySelectorAll(".terms-actions").forEach((el) => el.remove());
        clone.querySelectorAll("h2, h3").forEach((el) => {
          el.style.color = "#2baf76";
        });
        clone.querySelectorAll("p, li").forEach((el) => {
          el.style.color = "#fff";
        });
        clone.querySelectorAll("strong").forEach((el) => {
          el.style.color = "#2baf76";
        });

        const wrapper = document.createElement("div");
        wrapper.style.position = "absolute";
        wrapper.style.left = "-9999px";
        wrapper.style.top = "0";
        wrapper.appendChild(clone);
        document.body.appendChild(wrapper);

        const options = {
          margin: 10,
          filename: "Bridal_Concepts_Uganda_Terms_and_Conditions.pdf",
          image: { type: "jpeg", quality: 0.98 },
          html2canvas: { scale: 2, backgroundColor: "#111" },
          jsPDF: { orientation: "portrait", unit: "mm", format: "a4" },
        };

        html2pdf()
          .set(options)
          .from(clone)
          .save()
          .finally(() => wrapper.remove());
      }

      const heroSlides = [
        {
          title: "Bridal Concepts Uganda",
          slogan: "Luxury . style . perfection",
          tagline:
            "Transforming your special moments into extraordinary memories with bespoke event decoration and styling",
          ctaText: "Book Your Event →",
          ctaAction: "showPage('book', event)",
        },
        {
          title: "Elegant Tents & Lighting",
          slogan: "Celebrate in glowing luxury",
          tagline:
            "Expert tent styling, ambient lighting, and unforgettable décor for every celebration",
          ctaText: "Explore Tents →",
          ctaAction: "showPage('tents', event)",
        },
        {
          title: "Table Setup & Backdrop",
          slogan: "Table scops and stage styling",
          tagline:
            "Showcasing elegant table layouts, high-table decorators, and dramatic backdrop designs for your event",
          ctaText: "See Table Styling →",
          ctaAction: "showPage('gallery', event)",
        },
      ];

      let heroSlideIndex = 0;
      let heroSlideTimer;

      function renderHeroSlideNav() {
        const nav = document.getElementById("heroSlideNav");
        nav.innerHTML = heroSlides
          .map(
            (_, index) =>
              `<button class="slide-dot ${index === 0 ? "active" : ""}" aria-label="Slide ${index + 1}" onclick="gotoHeroSlide(${index})"></button>`,
          )
          .join("");
      }

      function updateHeroSlide(index) {
        const slides = document.querySelectorAll(".hero-slide");
        slides.forEach((slide, idx) => {
          slide.classList.toggle("active", idx === index);
        });

        document.querySelectorAll(".slide-dot").forEach((dot, idx) => {
          dot.classList.toggle("active", idx === index);
        });

        const slide = heroSlides[index];
        document.querySelector(".hero-title").textContent = slide.title;
        document.querySelector(".hero-slogan").textContent = slide.slogan;
        document.querySelector(".hero-tagline").textContent = slide.tagline;
        const cta = document.querySelector(".hero-cta");
        cta.textContent = slide.ctaText;
        cta.setAttribute("onclick", slide.ctaAction);
        heroSlideIndex = index;
      }

      function gotoHeroSlide(index) {
        updateHeroSlide(index);
        resetHeroSlideTimer();
      }

      function resetHeroSlideTimer() {
        if (heroSlideTimer) {
          clearInterval(heroSlideTimer);
        }
        heroSlideTimer = setInterval(() => {
          const nextIndex = (heroSlideIndex + 1) % heroSlides.length;
          updateHeroSlide(nextIndex);
        }, 6000);
      }

      function initHeroSlider() {
        renderHeroSlideNav();
        updateHeroSlide(0);
        resetHeroSlideTimer();
      }

      initHeroSlider();

      function selectAgent(index) {
        document.querySelectorAll(".agent-item").forEach((item) => {
          item.classList.remove("active");
        });
        document.querySelectorAll(".agent-item")[index].classList.add("active");

        const agents = ["Moses Kabugo", "Nekesa Lydia", "Support Team"];
        document.getElementById("activeAgentName").textContent = agents[index];
      }

      function handleKeyPress(event) {
        if (event.key === "Enter") {
          event.preventDefault();
          sendMessage();
        }
      }

      function sendMessage() {
        const input = document.getElementById("messageInput");
        const message = input.value.trim();

        if (!message) return;

        const chatMessages = document.getElementById("chatMessages");
        const now = new Date();
        const timeString =
          now.getHours().toString().padStart(2, "0") +
          ":" +
          now.getMinutes().toString().padStart(2, "0");

        const userMessageDiv = document.createElement("div");
        userMessageDiv.className = "chat-message user";
        userMessageDiv.innerHTML = `
          <div class="message-content">
            <div class="message-text">${escapeHtml(message)}</div>
            <div class="message-time">${timeString}</div>
          </div>
          <div class="message-avatar">You</div>
        `;
        chatMessages.appendChild(userMessageDiv);

        input.value = "";
        input.focus();
        chatMessages.scrollTop = chatMessages.scrollHeight;

        setTimeout(() => {
          const agent = document.querySelector(".agent-item.active");
          const agentName = agent.querySelector(".agent-name").textContent;
          const initials = agentName
            .split(" ")
            .map((n) => n[0])
            .join("");

          const responseText = getChatResponse(message);
          const responseTime =
            new Date().getHours().toString().padStart(2, "0") +
            ":" +
            new Date().getMinutes().toString().padStart(2, "0");

          const agentResponseDiv = document.createElement("div");
          agentResponseDiv.className = "chat-message";
          agentResponseDiv.innerHTML = `
            <div class="message-avatar">${initials}</div>
            <div class="message-content">
              <div class="message-text">${escapeHtml(responseText)}</div>
              <div class="message-time">${responseTime}</div>
            </div>
          `;
          chatMessages.appendChild(agentResponseDiv);
          chatMessages.scrollTop = chatMessages.scrollHeight;
        }, 800);
      }

      const chatResponseState = {
        lastCategory: "",
        lastTemplateIndex: {},
        lastFollowUpIndex: -1,
      };

      const packageQuestions = [
        "Which package level suits you best — Basic, Standard, or Premium?",
        "Would you like help choosing the right package for your event?",
        "Do you want me to suggest the best package for your guest count and style?",
      ];

      function chooseResponse(choices, category) {
        const previousIndex = chatResponseState.lastTemplateIndex[category];
        let index = Math.floor(Math.random() * choices.length);
        if (choices.length > 1 && index === previousIndex) {
          index = (index + 1) % choices.length;
        }
        chatResponseState.lastTemplateIndex[category] = index;
        chatResponseState.lastCategory = category;
        return choices[index];
      }

      function chooseFollowUp() {
        let index = Math.floor(Math.random() * packageQuestions.length);
        if (
          packageQuestions.length > 1 &&
          index === chatResponseState.lastFollowUpIndex
        ) {
          index = (index + 1) % packageQuestions.length;
        }
        chatResponseState.lastFollowUpIndex = index;
        return packageQuestions[index];
      }

      function getChatResponse(message) {
        const text = message.toLowerCase();
        const contains = (keywords) =>
          keywords.some((keyword) => text.includes(keyword));
        const followUp = chooseFollowUp();

        if (
          contains([
            "send prices",
            "send price",
            "send pricing",
            "price list",
            "send full list",
            "full list",
            "send package list",
            "list prices",
            "full prices",
          ]) &&
          contains(["wedding", "bride", "groom", "marriage", "married"])
        ) {
          return (
            "Wedding package prices:\n" +
            "- Basic Wedding Package: from UGX 1,500,000 — includes backdrop, aisle décor, simple floral accents, ceremony styling, and standard lighting.\n" +
            "- Middle Wedding Package: from UGX 3,500,000 — adds premium stage décor, lounge styling, enhanced lighting, table décor, and richer floral arrangements.\n" +
            "- First Class Wedding Package: from UGX 6,000,000 — includes luxury stage draping, full lighting design, floral installations, VIP seating décor, entrance styling, and custom signage.\n" +
            "- Ultimate Wedding Experience: custom quote based on guest count, tent setup, venue styling, and special extras like dance floors, photo walls, and atmospheric lighting.\n\n" +
            "If you want, I can also send the full list for birthday, introduction, baby shower, bridal shower, and tent packages."
          );
        }

        if (
          contains([
            "send prices",
            "send price",
            "send pricing",
            "price list",
            "send full list",
            "full list",
            "send package list",
            "list prices",
            "full prices",
          ])
        ) {
          return (
            "Full package price list:\n" +
            "- Birthday Packages: Basic from UGX 150,000, Standard from UGX 500,000, Premium from UGX 1,200,000 depending on theme and guest count.\n" +
            "- Wedding Packages: Basic from UGX 1,500,000, Middle from UGX 3,500,000, First Class from UGX 6,000,000, Ultimate custom pricing available.\n" +
            "- Introduction Packages: Basic from UGX 800,000, Standard from UGX 1,800,000, Premium from UGX 3,500,000 on cultural styling and installation size.\n" +
            "- Baby Shower Packages: Basic from UGX 250,000, Standard from UGX 700,000, Premium from UGX 1,500,000 based on reveal or lounge styling.\n" +
            "- Bridal Shower Packages: Basic from UGX 300,000, Standard from UGX 900,000, Premium from UGX 2,000,000 with floral and lounge upgrades.\n" +
            "- Tent Packages: Ordinary Tent from UGX 450,000, Pagora Tent from UGX 900,000, Mulflex Tent from UGX 1,800,000, Mega Tent from UGX 4,500,000 plus decoration costs.\n\n" +
            "Tell me which event type or package you want next, and I can explain what each price includes."
          );
        }

        if (
          contains([
            "birthday",
            "birth",
            "bday",
            "cake",
            "party",
            "celebration",
          ])
        ) {
          return (
            chooseResponse(
              [
                "We create memorable birthday celebrations with options for Basic, Standard, and Premium packages. Each can include a themed backdrop, balloon décor, lighting, table styling, and floral accents tailored for your day.",
                "For birthday events, we offer customizable styling from simple elegance to full luxury setups. Every package can be adjusted for your guest count, color palette, and venue format.",
              ],
              "birthday",
            ) +
            "\n\n" +
            "Tell me your expected guest count, theme preference, and whether this is indoor or outdoor, and I will match you to the right birthday package.\n\n" +
            followUp
          );
        }

        if (contains(["wedding", "bride", "groom", "marriage", "married"])) {
          return (
            chooseResponse(
              [
                "Weddings are handled from ceremony to reception with packages that range from Basic to Middle and First Class. Available options include stage styling, floral installations, aisle décor, lighting, and seating details.",
                "Our wedding décor packages are built for grand celebrations and intimate gatherings alike. We can style the stage, lounge areas, entrances, and tables to fit your chosen colors and ceremony flow.",
              ],
              "wedding",
            ) +
            "\n\n" +
            "Share your guest count, venue type, and color theme so I can recommend the package level that will work best for your wedding.\n\n" +
            followUp
          );
        }

        if (contains(["introduction", "kwanjula", "kukyala", "kuyala"])) {
          return (
            chooseResponse(
              [
                "Introduction ceremony décor focuses on cultural expression, rich fabrics, and polished presentation. We can style the stage, VIP seating, welcome areas, and traditional features for a beautiful Kwanjula.",
                "For Kwanjula or Kukyala, we craft décor that honors tradition while keeping the setup elegant. Available services include backdrop design, lighting, seating décor, and special cultural details.",
              ],
              "introduction",
            ) +
            "\n\n" +
            "Let me know approximately how many guests and which customs you want included, and I will guide you to the ideal introduction package.\n\n" +
            followUp
          );
        }

        if (contains(["baby shower", "baby", "shower", "gender", "arrival"])) {
          return (
            chooseResponse(
              [
                "Baby shower décor is soft, joyful, and tailored to your theme. We can style the venue with balloons, signs, table décor, and lighting that fits a gentle or luxury celebration.",
                "For a baby shower, we create delicate setups with pastel palettes, mood lighting, welcome décor, and styled tables. Packages range from cozy comfort to full celebration styling.",
              ],
              "babyShower",
            ) +
            "\n\n" +
            "Tell me if you want a gender reveal, a neutral design, or a fully themed party, and I will share the best package choice.\n\n" +
            followUp
          );
        }

        if (contains(["bridal shower", "bridal", "bachelorette"])) {
          return (
            chooseResponse(
              [
                "Bridal shower décor brings elegant lounge styling, floral touches, and celebratory accents. We can design intimate gatherings or more lavish arrangements depending on your vision.",
                "We offer bridal shower packages that blend chic styling with comfort. From floral backdrops to lighting and seating, the décor can reflect your preferred mood and guest flow.",
              ],
              "bridal",
            ) +
            "\n\n" +
            "Share your guest size and preferred look, and I will recommend the package that fits your bridal shower.\n\n" +
            followUp
          );
        }

        if (contains(["tent", "tents", "marquee", "pavilion"])) {
          return (
            chooseResponse(
              [
                "We provide tents for every size: Ordinary Tents for up to 30 guests, Pagora Tents for 70–150 guests, Mulflex Tents for 100–500 guests, and Mega Tents for 500–5000 guests.",
                "Our tent selection includes small, medium, and large options with full interior styling. Each tent can be dressed with draping, lighting, flooring, and seating to fit your event.",
              ],
              "tents",
            ) +
            "\n\n" +
            "Please tell me the guest count, event type, and whether you want an indoor or outdoor setup so I can pick the right tent and décor package.\n\n" +
            followUp
          );
        }

        if (
          contains(["price", "pricing", "cost", "quote", "budget", "estimate"])
        ) {
          return (
            chooseResponse(
              [
                "Pricing is based on event type, package level, guest count, and styling details. We keep it clear so you can choose the best setup for your needs.",
                "Our packages are tailored around your budget and event size. With the right guest count and package, I can explain what to expect for costs and what's included.",
              ],
              "pricing",
            ) +
            "\n\n" +
            "Tell me the event type and how many guests you expect, and I will describe the best package options and cost range.\n\n" +
            followUp
          );
        }

        if (
          contains([
            "location",
            "where are you",
            "where is",
            "address",
            "place",
            "office",
            "branch",
            "head office",
            "location details",
          ])
        ) {
          return (
            "Our main office is located in Kampala, Uganda, and we serve events across the city and surrounding districts. " +
            "For WhatsApp and direct planning, contact us on +256 751 215 607 or call 0747378298. " +
            "If you need the exact office address or a site visit, I can share that with you too.\n\n" +
            followUp
          );
        }

        if (contains(["contact", "phone", "whatsapp", "call", "email"])) {
          return (
            chooseResponse(
              [
                "You can contact us at 0747378298 or WhatsApp +256 751 215 607 for quick assistance. We are ready to help you plan the décor and confirm the booking.",
                "Reach out directly by phone or WhatsApp at the numbers above. I can also continue helping here by asking about your event details.",
              ],
              "contact",
            ) +
            "\n\n" +
            "If you want, I can start by asking your event type, guest count, and preferred date.\n\n" +
            followUp
          );
        }

        if (
          contains([
            "hello",
            "hi",
            "hey",
            "good morning",
            "good afternoon",
            "good evening",
          ])
        ) {
          return (
            chooseResponse(
              [
                "Hello! I'm here to help you with event décor for birthdays, weddings, introductions, tents, and more.",
                "Hi there! I can guide you through our event décor packages and help pick the right style for your celebration.",
              ],
              "greeting",
            ) +
            "\n\n" +
            "Start by telling me what kind of event you are planning and I will suggest the best package.\n\n" +
            followUp
          );
        }

        return (
          chooseResponse(
            [
              "I am here to help with event décor details for birthdays, weddings, introductions, baby showers, bridal showers, and tent setups.",
              "Ask me about your event type, guest count, theme, or budget and I will give you a recommendation based on our package options.",
            ],
            "fallback",
          ) +
          "\n\n" +
          "Tell me a bit more about your event and I will keep the conversation going with the right package suggestions.\n\n" +
          followUp
        );
      }

      function escapeHtml(text) {
        const map = {
          "&": "&amp;",
          "<": "&lt;",
          ">": "&gt;",
          '"': "&quot;",
          "'": "&#039;",
        };
        return text.replace(/[&<>"']/g, (m) => map[m]);
      }
    </script>
    <script
      async
      defer
      src="https://maps.googleapis.com/maps/api/js?key=YOUR_API_KEY_HERE&libraries=places&callback=initDistanceEstimator"
    ></script>
  </body>
</html>
