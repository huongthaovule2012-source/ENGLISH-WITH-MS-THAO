# ENGLISH-WITH-MS-THAO
PASS ALL THE EXAMS
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="artifact-type" content="tool">
  <meta name="design-style" content="nocturne">
  <title>Bài tập Ms Thảo — Ôn tập Tiếng Anh 9 Unit 7: Natural Wonders of the World (Giáng Sinh)</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=EB+Garamond:ital,wght@0,400..700;1,400..600&family=Plus+Jakarta+Sans:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/lucide@1.43.0/dist/umd/lucide.min.js"></script>
  <style>
    :root {
      color-scheme: dark;

      /* 1. Nocturne style tokens */
      --background: #0a101d;
      --surface-container-low: #0e1626;
      --surface-container: #111b2e;
      --surface-container-high: #17243c;

      /* Text */
      --on-surface: #f2ece1;
      --on-surface-variant: #9ba8bf;

      /* Borders */
      --outline: #384d73;
      --outline-variant: #21304d;

      /* Accents */
      --primary: #dfaa5b;
      --on-primary: #0a101d;
      --primary-container: #2b261c;
      --on-primary-container: #f5dcb0;
      --secondary: #687a99;
      --tertiary: #7cc4e8;
      --error: #f27474;
      --on-error: #1a0606;

      /* Data series */
      --data-1: #dfaa5b;
      --data-2: #7cc4e8;
      --data-3: #52d19c;
      --data-4: #e07a5f;
      --data-context: #4a5d80;

      /* Fonts */
      --font-headline: 'EB Garamond', Georgia, serif;
      --font-body: 'Plus Jakarta Sans', system-ui, sans-serif;
      --font-label: 'JetBrains Mono', monospace;

      /* Shape */
      --rounded: 0.25rem;
      --rounded-lg: 0.5rem;
      --rounded-full: 9999px;

      /* Style effects */
      --hairline: 1px solid var(--outline-variant);
      --hairline-strong: 1px solid var(--outline);
      --panel-highlight: inset 0 1px 0 rgba(242, 236, 225, 0.05);
      --brass-glow: radial-gradient(circle at 88% 12%, rgba(223, 170, 91, 0.10), transparent 48%);
      --tree-glow: radial-gradient(circle at 50% 45%, rgba(82, 209, 156, 0.12), transparent 65%);
      --heading-tracking: -0.015em;
      --label-tracking: 0.06em;
      --sky-tint: color-mix(in srgb, var(--tertiary) 12%, transparent);
      --brass-tint: color-mix(in srgb, var(--primary) 14%, transparent);
      --mint-tint: color-mix(in srgb, var(--positive) 14%, transparent);
      --error-tint: color-mix(in srgb, var(--error) 14%, transparent);
      --warning-tint: color-mix(in srgb, var(--warning) 14%, transparent);
      --snow-color: rgba(242, 236, 225, 0.85);
      --snow-color-soft: rgba(124, 196, 232, 0.55);

      /* 3. Shared semantic, focus, type scale, spacing, motion */
      --positive: #52d19c;
      --on-positive: #071f15;
      --warning: #e09f5a;
      --on-warning: #1c1004;
      --focus: var(--primary);
      --focus-ring: 0 0 0 3px color-mix(in srgb, var(--focus) 45%, transparent);

      /* Focused Tool type scale */
      --display-size: clamp(1.85rem, 1.4rem + 1.4vw, 2.5rem);
      --headline-size: clamp(1.35rem, 1.15rem + 0.6vw, 1.65rem);
      --subhead-size: clamp(1.0625rem, 1rem + 0.25vw, 1.2rem);
      --body-size: clamp(0.9375rem, 0.9rem + 0.15vw, 1rem);
      --label-size: 0.75rem;

      /* Spacing scale */
      --space-xs: 0.25rem;
      --space-sm: 0.5rem;
      --space-md: 1rem;
      --space-lg: 1.5rem;
      --space-xl: 2.5rem;
      --space-2xl: 4rem;
      --space-3xl: 6rem;

      /* Motion */
      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
      --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
      --dur-micro: 120ms;
      --dur-short: 220ms;
      --dur-long: 420ms;
    }

    /* Base reset */
    *, *::before, *::after { box-sizing: border-box; }
    html, body {
      overflow-x: clip;
      margin: 0;
      padding: 0;
      background-color: var(--background);
      color: var(--on-surface);
      font-family: var(--font-body);
      font-size: var(--body-size);
      line-height: 1.55;
      scroll-behavior: smooth;
    }
    header { position: static !important; }

    button, input, select, textarea {
      font-family: inherit;
      font-size: inherit;
      color: inherit;
    }

    #snow-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1;
      transition: opacity var(--dur-long) var(--ease-out);
    }
    #snow-canvas.is-hidden {
      opacity: 0;
    }

    .app-shell {
      position: relative;
      z-index: 2;
    }

    .page-grid {
      display: grid;
      gap: var(--space-xl);
      padding: var(--space-lg);
      max-width: 1160px;
      margin: 0 auto;
      overflow: hidden;
    }
    .page-grid * { min-width: 0; }

    /* Hero header */
    .hero-header {
      background-color: var(--background);
      background-image: var(--brass-glow);
      border: var(--hairline);
      border-radius: var(--rounded-lg);
      padding: var(--space-xl);
      box-shadow: var(--panel-highlight);
    }

    .hero-top-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-md);
      margin-bottom: var(--space-md);
    }

    .coord-label {
      font-family: var(--font-label);
      font-size: var(--label-size);
      letter-spacing: var(--label-tracking);
      text-transform: uppercase;
      color: var(--primary);
      display: inline-flex;
      align-items: center;
      gap: var(--space-sm);
    }

    .utility-bar {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
    }

    .hero-title {
      font-family: var(--font-headline);
      font-weight: 500;
      font-size: var(--display-size);
      letter-spacing: var(--heading-tracking);
      line-height: 1.12;
      color: var(--on-surface);
      margin: 0 0 var(--space-sm) 0;
    }
    .hero-title em {
      font-style: italic;
      color: var(--primary);
      font-weight: 400;
    }

    .hero-lede {
      color: var(--on-surface-variant);
      max-width: 68ch;
      margin: 0 0 var(--space-lg) 0;
    }

    .nav-strip {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
      padding-top: var(--space-md);
      border-top: var(--hairline);
    }

    .nav-pill {
      display: inline-flex;
      align-items: center;
      gap: var(--space-sm);
      min-height: 44px;
      padding: var(--space-xs) var(--space-md);
      background: var(--surface-container);
      border: var(--hairline);
      border-radius: var(--rounded);
      color: var(--on-surface);
      text-decoration: none;
      font-size: 0.875rem;
      font-weight: 500;
      transition: background-color var(--dur-micro) var(--ease-out), border-color var(--dur-micro) var(--ease-out);
    }
    .nav-pill:hover {
      background: var(--surface-container-high);
      border-color: var(--primary);
      color: var(--primary);
    }
    .nav-pill:focus-visible {
      outline: 2px solid var(--focus);
      outline-offset: 2px;
    }

    /* Progress & Christmas Tree Summary Grid */
    .overview-grid {
      display: grid;
      grid-template-columns: minmax(0, 1.35fr) minmax(0, 0.85fr);
      gap: var(--space-lg);
      align-items: stretch;
    }

    .panel {
      background: var(--surface-container);
      border: var(--hairline);
      box-shadow: var(--panel-highlight);
      border-radius: var(--rounded-lg);
      padding: var(--space-lg);
    }

    .panel-low {
      background: var(--surface-container-low);
      border: var(--hairline);
      border-radius: var(--rounded-lg);
      padding: var(--space-lg);
    }

    .observation-well {
      background: var(--background);
      border: var(--hairline);
      border-radius: var(--rounded);
      padding: var(--space-md);
    }

    .tree-panel {
      display: flex;
      align-items: center;
      gap: var(--space-lg);
      background-image: var(--tree-glow);
    }

    .tree-svg-wrap {
      flex-shrink: 0;
      width: 120px;
      height: 148px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .progress-list {
      display: grid;
      gap: var(--space-md);
      width: 100%;
    }

    .progress-row {
      display: grid;
      gap: var(--space-xs);
    }

    .progress-meta {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: var(--space-sm);
    }

    .progress-label {
      font-size: 0.875rem;
      font-weight: 600;
      color: var(--on-surface);
    }

    .progress-value {
      font-family: var(--font-label);
      font-size: var(--label-size);
      font-variant-numeric: tabular-nums;
      color: var(--primary);
    }

    .progress-track {
      height: 8px;
      background: var(--background);
      border: var(--hairline);
      border-radius: var(--rounded-full);
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: var(--primary);
      border-radius: var(--rounded-full);
      transition: width var(--dur-long) var(--ease-out);
    }
    .progress-fill.is-sky { background: var(--tertiary); }
    .progress-fill.is-mint { background: var(--positive); }

    /* Section Headings */
    .section-block {
      display: grid;
      gap: var(--space-lg);
      padding-top: var(--space-md);
    }

    .section-head {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-end;
      gap: var(--space-md);
      padding-bottom: var(--space-md);
      border-bottom: var(--hairline);
    }

    .section-kicker {
      font-family: var(--font-label);
      font-size: var(--label-size);
      letter-spacing: var(--label-tracking);
      text-transform: uppercase;
      color: var(--tertiary);
      margin-bottom: var(--space-xs);
    }

    .section-title {
      font-family: var(--font-headline);
      font-weight: 500;
      font-size: var(--headline-size);
      letter-spacing: var(--heading-tracking);
      line-height: 1.15;
      margin: 0;
      color: var(--on-surface);
    }
    .section-title em {
      font-style: italic;
      color: var(--primary);
      font-weight: 400;
    }

    .section-desc {
      color: var(--on-surface-variant);
      max-width: 65ch;
      margin: var(--space-xs) 0 0 0;
      font-size: 0.9375rem;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: var(--space-sm);
      min-height: 44px;
      padding: var(--space-sm) var(--space-md);
      border-radius: var(--rounded);
      font-family: var(--font-body);
      font-size: 0.875rem;
      font-weight: 600;
      cursor: pointer;
      border: var(--hairline-strong);
      background: var(--surface-container-high);
      color: var(--on-surface);
      transition: background-color var(--dur-micro) var(--ease-out),
                  transform var(--dur-micro) var(--ease-out),
                  border-color var(--dur-micro) var(--ease-out),
                  opacity var(--dur-micro) var(--ease-out);
    }
    .btn:hover:not(:disabled) {
      background: var(--surface-container);
      border-color: var(--primary);
    }
    .btn:active:not(:disabled) {
      transform: scale(0.98);
    }
    .btn:focus-visible {
      outline: 2px solid var(--focus);
      outline-offset: 2px;
    }
    .btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .btn-primary {
      background: var(--primary);
      color: var(--on-primary);
      border-color: var(--primary);
    }
    .btn-primary:hover:not(:disabled) {
      background: var(--on-primary-container);
      border-color: var(--on-primary-container);
      color: var(--on-primary);
    }

    .btn-sky {
      background: var(--sky-tint);
      color: var(--tertiary);
      border: 1px solid color-mix(in srgb, var(--tertiary) 45%, transparent);
    }
    .btn-sky:hover:not(:disabled) {
      background: color-mix(in srgb, var(--tertiary) 22%, transparent);
      border-color: var(--tertiary);
    }

    .btn-mint {
      background: var(--mint-tint);
      color: var(--positive);
      border: 1px solid color-mix(in srgb, var(--positive) 45%, transparent);
    }
    .btn-mint:hover:not(:disabled) {
      background: color-mix(in srgb, var(--positive) 22%, transparent);
      border-color: var(--positive);
    }

    .btn-sm {
      min-height: 36px;
      padding: var(--space-xs) var(--space-sm);
      font-size: 0.8125rem;
    }

    .btn-toggle.is-active {
      background: var(--brass-tint);
      border-color: var(--primary);
      color: var(--primary);
    }

    /* Badges */
    .badge {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      padding: var(--space-xs) var(--space-sm);
      border-radius: var(--rounded);
      font-family: var(--font-label);
      font-size: var(--label-size);
      letter-spacing: 0.03em;
      background: var(--sky-tint);
      color: var(--tertiary);
      border: 1px solid color-mix(in srgb, var(--tertiary) 35%, transparent);
    }
    .badge-brass {
      background: var(--brass-tint);
      color: var(--primary);
      border-color: color-mix(in srgb, var(--primary) 40%, transparent);
    }
    .badge-mint {
      background: var(--mint-tint);
      color: var(--positive);
      border-color: color-mix(in srgb, var(--positive) 40%, transparent);
    }
    .badge-error {
      background: var(--error-tint);
      color: var(--error);
      border-color: color-mix(in srgb, var(--error) 40%, transparent);
    }

    /* Section 1: Pronunciation & Vocab */
    .phonics-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(320px, 100%), 1fr));
      gap: var(--space-lg);
    }

    .phonics-card {
      display: grid;
      gap: var(--space-md);
    }

    .phonics-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-md);
    }

    .phonics-symbol {
      font-family: var(--font-label);
      font-size: 1.5rem;
      font-weight: 600;
      color: var(--primary);
      background: var(--brass-tint);
      border: 1px solid color-mix(in srgb, var(--primary) 35%, transparent);
      padding: var(--space-xs) var(--space-md);
      border-radius: var(--rounded);
    }
    .phonics-symbol.is-sky {
      color: var(--tertiary);
      background: var(--sky-tint);
      border-color: color-mix(in srgb, var(--tertiary) 35%, transparent);
    }

    .step-list {
      margin: 0;
      padding: 0;
      list-style: none;
      display: grid;
      gap: var(--space-sm);
    }
    .step-item {
      display: grid;
      grid-template-columns: auto minmax(0, 1fr);
      gap: var(--space-sm);
      align-items: start;
      font-size: 0.9rem;
      color: var(--on-surface-variant);
    }
    .step-num {
      font-family: var(--font-label);
      font-size: 0.75rem;
      color: var(--primary);
      background: var(--background);
      border: var(--hairline);
      padding: 2px 7px;
      border-radius: var(--rounded);
    }

    .chip-row {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
    }

    .sound-chip {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      min-height: 38px;
      padding: var(--space-xs) var(--space-sm);
      border-radius: var(--rounded);
      background: var(--background);
      border: var(--hairline-strong);
      cursor: pointer;
      font-size: 0.875rem;
      transition: border-color var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }
    .sound-chip:hover {
      border-color: var(--tertiary);
      background: var(--surface-container-high);
    }
    .sound-chip:focus-visible {
      outline: 2px solid var(--focus);
      outline-offset: 2px;
    }
    .sound-chip .ipa {
      font-family: var(--font-label);
      font-size: 0.75rem;
      color: var(--on-surface-variant);
    }

    /* Speaking Unlock Studio */
    .stage-tabs {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(220px, 100%), 1fr));
      gap: var(--space-sm);
    }

    .stage-btn {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: var(--space-sm);
      min-height: 52px;
      padding: var(--space-sm) var(--space-md);
      background: var(--surface-container-low);
      border: var(--hairline);
      border-radius: var(--rounded);
      cursor: pointer;
      text-align: left;
      transition: border-color var(--dur-micro) var(--ease-out), background-color var(--dur-micro) var(--ease-out);
    }
    .stage-btn:hover:not(:disabled) {
      background: var(--surface-container-high);
      border-color: var(--outline);
    }
    .stage-btn.is-active {
      background: var(--surface-container-high);
      border-color: var(--primary);
      box-shadow: inset 3px 0 0 var(--primary);
    }
    .stage-btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }

    .word-track {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
    }

    .word-node {
      display: inline-flex;
      align-items: center;
      gap: var(--space-xs);
      min-height: 40px;
      padding: var(--space-xs) var(--space-sm);
      border-radius: var(--rounded);
      font-family: var(--font-label);
      font-size: 0.8125rem;
      background: var(--background);
      border: var(--hairline);
      color: var(--on-surface-variant);
      cursor: pointer;
    }
    .word-node.is-unlocked {
      border-color: color-mix(in srgb, var(--positive) 45%, transparent);
      color: var(--positive);
      background: var(--mint-tint);
    }
    .word-node.is-current {
      border-color: var(--primary);
      color: var(--primary);
      background: var(--brass-tint);
      font-weight: 600;
    }
    .word-node:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .speak-stage-card {
      display: grid;
      grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.85fr);
      gap: var(--space-lg);
      align-items: stretch;
    }

    .vocab-focus-word {
      font-family: var(--font-headline);
      font-size: clamp(2rem, 1.5rem + 1.5vw, 2.75rem);
      font-weight: 500;
      color: var(--on-surface);
      line-height: 1.1;
      margin: 0;
    }

    .vocab-meta-line {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: var(--space-sm);
      margin: var(--space-sm) 0 var(--space-md) 0;
    }

    .ipa-tag {
      font-family: var(--font-label);
      font-size: 0.9375rem;
      color: var(--tertiary);
    }

    .vocab-meaning {
      font-size: 1.125rem;
      font-weight: 600;
      color: var(--primary);
      margin: 0 0 var(--space-sm) 0;
    }

    .vocab-example {
      background: var(--background);
      border-left: 3px solid var(--outline);
      padding: var(--space-sm) var(--space-md);
      border-radius: 0 var(--rounded) var(--rounded) 0;
      font-size: 0.9375rem;
    }
    .vocab-example p {
      margin: 0;
    }
    .vocab-example .vi-trans {
      color: var(--on-surface-variant);
      font-size: 0.875rem;
      margin-top: var(--space-xs);
    }

    .mic-studio-box {
      background: var(--background);
      border: var(--hairline-strong);
      border-radius: var(--rounded-lg);
      padding: var(--space-lg);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: var(--space-md);
    }

    .mic-wave {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
      height: 44px;
      padding: var(--space-xs);
      background: var(--surface-container-low);
      border: var(--hairline);
      border-radius: var(--rounded);
    }
    .mic-bar {
      width: 5px;
      height: 10px;
      border-radius: var(--rounded-full);
      background: var(--outline);
      transition: height 90ms linear, background-color var(--dur-micro) var(--ease-out);
    }
    .mic-wave.is-listening .mic-bar {
      background: var(--primary);
    }
    .mic-wave.is-passed .mic-bar {
      background: var(--positive);
    }

    .mic-feedback {
      font-size: 0.875rem;
      padding: var(--space-sm) var(--space-md);
      border-radius: var(--rounded);
      border: var(--hairline);
      background: var(--surface-container-low);
      color: var(--on-surface-variant);
      min-height: 54px;
      display: flex;
      align-items: center;
      gap: var(--space-sm);
    }
    .mic-feedback.is-success {
      background: var(--mint-tint);
      border-color: color-mix(in srgb, var(--positive) 45%, transparent);
      color: var(--positive);
    }
    .mic-feedback.is-warn {
      background: var(--warning-tint);
      border-color: color-mix(in srgb, var(--warning) 45%, transparent);
      color: var(--warning);
    }
    .mic-feedback.is-error {
      background: var(--error-tint);
      border-color: color-mix(in srgb, var(--error) 45%, transparent);
      color: var(--error);
    }

    /* Reference Vocabulary Table */
    .filter-row {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: var(--space-sm);
    }

    .table-wrap {
      overflow-x: auto;
      border: var(--hairline);
      border-radius: var(--rounded);
      background: var(--background);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      font-size: 0.9rem;
    }
    th {
      font-family: var(--font-label);
      font-size: var(--label-size);
      letter-spacing: var(--label-tracking);
      text-transform: uppercase;
      color: var(--on-surface-variant);
      background: var(--surface-container-low);
      padding: var(--space-sm) var(--space-md);
      border-bottom: var(--hairline);
    }
    td {
      padding: var(--space-sm) var(--space-md);
      border-bottom: var(--hairline);
      vertical-align: top;
    }
    tr:last-child td { border-bottom: 0; }
    tr:hover td { background: var(--surface-container-low); }

    /* Section 2: Grammar Visuals */
    .formula-banner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: var(--space-sm);
      padding: var(--space-lg);
      background: var(--background);
      border: var(--hairline-strong);
      border-radius: var(--rounded-lg);
    }

    .f-block {
      display: inline-flex;
      flex-direction: column;
      padding: var(--space-xs) var(--space-md);
      border-radius: var(--rounded);
      border: var(--hairline);
      background: var(--surface-container);
    }
    .f-block-label {
      font-family: var(--font-label);
      font-size: 0.6875rem;
      text-transform: uppercase;
      color: var(--on-surface-variant);
    }
    .f-block-code {
      font-family: var(--font-label);
      font-size: 0.9375rem;
      font-weight: 600;
      color: var(--on-surface);
    }
    .f-block.is-brass {
      border-color: color-mix(in srgb, var(--primary) 50%, transparent);
      background: var(--brass-tint);
    }
    .f-block.is-brass .f-block-code { color: var(--primary); }
    .f-block.is-sky {
      border-color: color-mix(in srgb, var(--tertiary) 50%, transparent);
      background: var(--sky-tint);
    }
    .f-block.is-sky .f-block-code { color: var(--tertiary); }
    .f-block.is-mint {
      border-color: color-mix(in srgb, var(--positive) 50%, transparent);
      background: var(--mint-tint);
    }
    .f-block.is-mint .f-block-code { color: var(--positive); }

    .transformer-box {
      display: grid;
      gap: var(--space-md);
    }

    .sentence-stage {
      background: var(--background);
      border: var(--hairline-strong);
      border-radius: var(--rounded-lg);
      padding: var(--space-lg);
      display: grid;
      gap: var(--space-md);
    }

    .sentence-big {
      font-family: var(--font-headline);
      font-size: clamp(1.3rem, 1.1rem + 0.6vw, 1.65rem);
      line-height: 1.4;
      color: var(--on-surface);
    }

    .hl-sky {
      color: var(--tertiary);
      background: var(--sky-tint);
      padding: 1px 6px;
      border-radius: var(--rounded);
    }
    .hl-brass {
      color: var(--primary);
      background: var(--brass-tint);
      padding: 1px 6px;
      border-radius: var(--rounded);
    }
    .hl-mint {
      color: var(--positive);
      background: var(--mint-tint);
      padding: 1px 6px;
      border-radius: var(--rounded);
    }

    .grammar-3col {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(300px, 100%), 1fr));
      gap: var(--space-lg);
    }

    .exceptions-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(320px, 100%), 1fr));
      gap: var(--space-lg);
    }

    .tip-callout {
      border-left: 3px solid var(--primary);
      background: var(--surface-container-low);
      padding: var(--space-md) var(--space-lg);
      border-radius: 0 var(--rounded) var(--rounded) 0;
    }

    /* Section 3: Type-Until-Correct Practice Arena */
    .mode-switch {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-sm);
    }

    .question-rail {
      display: flex;
      flex-wrap: wrap;
      gap: var(--space-xs);
    }

    .q-pill {
      min-width: 44px;
      min-height: 40px;
      padding: var(--space-xs) var(--space-sm);
      border-radius: var(--rounded);
      border: var(--hairline);
      background: var(--background);
      font-family: var(--font-label);
      font-size: 0.8125rem;
      color: var(--on-surface-variant);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
      cursor: pointer;
    }
    .q-pill.is-done {
      background: var(--mint-tint);
      border-color: color-mix(in srgb, var(--positive) 45%, transparent);
      color: var(--positive);
    }
    .q-pill.is-active {
      background: var(--brass-tint);
      border-color: var(--primary);
      color: var(--primary);
      font-weight: 600;
    }
    .q-pill:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .practice-card {
      display: grid;
      gap: var(--space-md);
    }

    .prompt-well {
      background: var(--background);
      border: var(--hairline-strong);
      border-radius: var(--rounded-lg);
      padding: var(--space-lg);
      display: grid;
      gap: var(--space-sm);
    }

    .prompt-en {
      font-family: var(--font-headline);
      font-size: clamp(1.25rem, 1.05rem + 0.5vw, 1.55rem);
      line-height: 1.45;
      color: var(--on-surface);
      margin: 0;
    }

    .starter-line {
      font-family: var(--font-label);
      font-size: 0.9375rem;
      color: var(--tertiary);
      padding: var(--space-sm) var(--space-md);
      background: var(--surface-container-low);
      border: var(--hairline);
      border-radius: var(--rounded);
    }

    .input-group {
      display: grid;
      gap: var(--space-xs);
    }

    .input-label {
      font-family: var(--font-label);
      font-size: var(--label-size);
      text-transform: uppercase;
      letter-spacing: var(--label-tracking);
      color: var(--on-surface-variant);
    }

    .input-row {
      display: flex;
      flex-wrap: wrap;
      align-items: end;
      gap: var(--space-sm);
    }

    .text-input {
      flex: 1 1 280px;
      min-height: 46px;
      padding: var(--space-sm) var(--space-md);
      background: var(--background);
      border: var(--hairline-strong);
      border-radius: var(--rounded);
      color: var(--on-surface);
      font-size: 1rem;
      transition: border-color var(--dur-micro) var(--ease-out), box-shadow var(--dur-micro) var(--ease-out);
    }
    .text-input:focus {
      outline: none;
      border-color: var(--primary);
      box-shadow: var(--focus-ring);
    }
    .text-input.is-correct {
      border-color: var(--positive);
      background: var(--mint-tint);
    }
    .text-input.is-wrong {
      border-color: var(--error);
    }

    .diagnostic-box {
      padding: var(--space-md);
      border-radius: var(--rounded);
      border: var(--hairline);
      background: var(--surface-container-low);
      display: grid;
      gap: var(--space-sm);
    }
    .diagnostic-box.is-error {
      background: var(--error-tint);
      border-color: color-mix(in srgb, var(--error) 45%, transparent);
    }
    .diagnostic-box.is-success {
      background: var(--mint-tint);
      border-color: color-mix(in srgb, var(--positive) 45%, transparent);
    }

    .hint-steps {
      display: grid;
      gap: var(--space-xs);
      margin-top: var(--space-xs);
    }

    .hint-step-card {
      background: var(--background);
      border: var(--hairline);
      border-left: 3px solid var(--tertiary);
      padding: var(--space-sm) var(--space-md);
      border-radius: 0 var(--rounded) var(--rounded) 0;
      font-size: 0.875rem;
    }

    /* Footer & Certificate */
    .cert-panel {
      background: var(--surface-container);
      background-image: var(--brass-glow);
      border: 1px solid color-mix(in srgb, var(--primary) 45%, transparent);
      border-radius: var(--rounded-lg);
      padding: var(--space-xl);
      display: grid;
      gap: var(--space-md);
    }

    .site-footer {
      border-top: var(--hairline);
      padding: var(--space-lg) 0 var(--space-2xl);
      color: var(--on-surface-variant);
      font-size: 0.875rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: var(--space-md);
    }

    /* Mini quiz in grammar */
    .mini-quiz-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(280px, 100%), 1fr));
      gap: var(--space-md);
    }
    .mini-opt {
      width: 100%;
      justify-content: flex-start;
      text-align: left;
      font-weight: 500;
    }
    .mini-opt.is-right {
      background: var(--mint-tint);
      border-color: var(--positive);
      color: var(--positive);
    }
    .mini-opt.is-wrong {
      background: var(--error-tint);
      border-color: var(--error);
      color: var(--error);
    }

    /* Responsive */
    @media (max-width: 860px) {
      .overview-grid,
      .speak-stage-card {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 640px) {
      .page-grid {
        padding: var(--space-md);
        gap: var(--space-lg);
      }
      .hero-header,
      .panel,
      .panel-low {
        padding: var(--space-md);
      }
      .tree-panel {
        flex-direction: column;
        align-items: flex-start;
      }
      .input-row {
        flex-direction: column;
        align-items: stretch;
      }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
      }
      #snow-canvas {
        display: none;
      }
    }
  </style>
</head>
<body>
  <canvas id="snow-canvas" aria-hidden="true"></canvas>

  <div class="app-shell">
    <main class="page-grid">
      <!-- HERO HEADER -->
      <header class="hero-header">
        <div class="hero-top-row">
          <div class="coord-label">
            <i data-lucide="sparkles" width="16" height="16"></i>
            <span>Bài tập Ms Thảo · Tiếng Anh 9 · Unit 7: Natural Wonders of the World</span>
          </div>
          <div class="utility-bar">
            <button type="button" class="btn btn-sm btn-toggle is-active" id="btn-snow" onclick="toggleSnow()" aria-pressed="true">
              <i data-lucide="snowflake" width="15" height="15"></i>
              <span>Tuyết rơi: Bật</span>
            </button>
            <button type="button" class="btn btn-sm btn-toggle is-active" id="btn-sfx" onclick="toggleSfx()" aria-pressed="true">
              <i data-lucide="volume-2" width="15" height="15"></i>
              <span>Âm thanh: Bật</span>
            </button>
            <button type="button" class="btn btn-sm btn-toggle" id="btn-music" onclick="toggleMusic()" aria-pressed="false">
              <i data-lucide="music" width="15" height="15"></i>
              <span>Nhạc Giáng Sinh: Tắt</span>
            </button>
            <button type="button" class="btn btn-sm" id="btn-reset" onclick="handleResetProgress(this)">
              <i data-lucide="rotate-ccw" width="15" height="15"></i>
              <span>Đặt lại tiến độ</span>
            </button>
          </div>
        </div>

        <h1 class="hero-title">Kỳ quan thiên nhiên &amp; <em>Câu gián tiếp</em> mùa Giáng Sinh</h1>
        <p class="hero-lede">
          Phòng học tương tác dành cho học sinh lớp 9 (đặc biệt hỗ trợ các bạn đang cần củng cố nền tảng). Hoàn thành từng thử thách để thắp sáng Cây thông Giáng Sinh: đọc mở khóa từ vựng bằng micro, nắm chắc 3 bước đổi câu hỏi Yes/No và gõ đáp án chuẩn xác đến khi đúng.
        </p>

        <nav class="nav-strip" aria-label="Điều hướng nhanh các phần học">
          <a href="#phan-1" class="nav-pill">
            <i data-lucide="mic" width="16" height="16"></i>
            <span>Phần 1: Từ vựng &amp; Phát âm (/sl/, /sn/)</span>
          </a>
          <a href="#phan-2" class="nav-pill">
            <i data-lucide="git-branch" width="16" height="16"></i>
            <span>Phần 2: Ngữ pháp Câu hỏi Yes/No</span>
          </a>
          <a href="#phan-3" class="nav-pill">
            <i data-lucide="keyboard" width="16" height="16"></i>
            <span>Phần 3: Thực hành gõ đến khi đúng</span>
          </a>
        </nav>
      </header>

      <!-- PROGRESS OVERVIEW & CHRISTMAS TREE -->
      <section class="overview-grid" aria-label="Bảng theo dõi tiến độ Giáng Sinh">
        <div class="panel tree-panel">
          <div class="tree-svg-wrap" aria-hidden="true">
            <svg viewBox="0 0 120 148" width="120" height="148" xmlns="http://www.w3.org/2000/svg">
              <!-- Trunk -->
              <rect x="52" y="122" width="16" height="18" rx="2" fill="var(--outline)" />
              <!-- Tree tiers -->
              <polygon points="60,20 26,64 94,64" fill="var(--surface-container-high)" stroke="var(--outline)" stroke-width="1.5" />
              <polygon points="60,46 18,95 102,95" fill="var(--surface-container-high)" stroke="var(--outline)" stroke-width="1.5" />
              <polygon points="60,72 12,124 108,124" fill="var(--surface-container-high)" stroke="var(--outline)" stroke-width="1.5" />
              <!-- Star on top -->
              <polygon id="tree-star" points="60,4 64,13 74,13 66,19 69,28 60,22 51,28 54,19 46,13 56,13" fill="var(--outline-variant)" stroke="var(--primary)" stroke-width="1.2" />
              <!-- Ornaments representing stages -->
              <circle id="orn-1" cx="48" cy="54" r="5.5" fill="var(--outline-variant)" stroke="var(--outline)" stroke-width="1" />
              <circle id="orn-2" cx="72" cy="56" r="5.5" fill="var(--outline-variant)" stroke="var(--outline)" stroke-width="1" />
              <circle id="orn-3" cx="40" cy="84" r="6" fill="var(--outline-variant)" stroke="var(--outline)" stroke-width="1" />
              <circle id="orn-4" cx="62" cy="82" r="6" fill="var(--outline-variant)" stroke="var(--outline)" stroke-width="1" />
              <circle id="orn-5" cx="81" cy="86" r="6" fill="var(--outline-variant)" stroke="var(--outline)" stroke-width="1" />
              <circle id="orn-6" cx="35" cy="112" r="6.5" fill="var(--outline-variant)" stroke="var(--outline)" stroke-width="1" />
              <circle id="orn-7" cx="60" cy="110" r="6.5" fill="var(--outline-variant)" stroke="var(--outline)" stroke-width="1" />
              <circle id="orn-8" cx="85" cy="112" r="6.5" fill="var(--outline-variant)" stroke="var(--outline)" stroke-width="1" />
            </svg>
          </div>
          <div class="progress-list">
            <div class="progress-row">
              <div class="progress-meta">
                <span class="progress-label">Phần 1 · Luyện nói mở khóa từ vựng</span>
                <span class="progress-value" id="prog-vocab-text">0 / 18 từ</span>
              </div>
              <div class="progress-track"><div class="progress-fill" id="prog-vocab-bar"></div></div>
            </div>
            <div class="progress-row">
              <div class="progress-meta">
                <span class="progress-label">Phần 2 · Kiểm tra nhanh ngữ pháp</span>
                <span class="progress-value" id="prog-grammar-text">0 / 3 câu</span>
              </div>
              <div class="progress-track"><div class="progress-fill is-sky" id="prog-grammar-bar"></div></div>
            </div>
            <div class="progress-row">
              <div class="progress-meta">
                <span class="progress-label">Phần 3 · Thực hành gõ đúng</span>
                <span class="progress-value" id="prog-practice-text">0 / 18 câu</span>
              </div>
              <div class="progress-track"><div class="progress-fill is-mint" id="prog-practice-bar"></div></div>
            </div>
          </div>
        </div>

        <div class="panel-low" style="display:flex; flex-direction:column; justify-content:space-between; gap: var(--space-md);">
          <div>
            <div class="section-kicker">Quy tắc phòng học</div>
            <h2 class="section-title" style="font-size: 1.25rem;">Vững chắc từng bước — Không bỏ sót</h2>
            <p class="section-desc" style="margin-top: var(--space-sm);">
              Ở <strong>Phần 1</strong>, em cần bấm micro đọc to từ vựng để mở khóa từ kế tiếp. Ở <strong>Phần 3</strong>, nếu gõ nhầm, hệ thống sẽ chỉ rõ lỗi ở bước nào bằng tiếng Việt để em tự sửa cho đến khi chính xác mới sang câu mới.
            </p>
          </div>
          <div class="observation-well" style="display:flex; align-items:center; justify-content:space-between; gap: var(--space-sm);">
            <span style="font-size: 0.875rem; color: var(--on-surface-variant);">Ngôi sao Giáng Sinh đã thắp sáng:</span>
            <span class="badge badge-brass" id="total-stars-badge">0 / 8 đèn</span>
          </div>
        </div>
      </section>

      <!-- ========================================================= -->
      <!-- PHẦN 1: TỪ VỰNG & PHÁT ÂM (/sl/ & /sn/) -->
      <!-- ========================================================= -->
      <section id="phan-1" class="section-block">
        <div class="section-head">
          <div>
            <div class="section-kicker">Phần 1 · Vocabulary &amp; Pronunciation</div>
            <h2 class="section-title">Ôn tập Từ vựng Unit 7 &amp; Cặp âm <em>/sl/ – /sn/</em></h2>
            <p class="section-desc">
              Bước 1: Nghe và phân biệt cách đặt lưỡi cặp âm /sl/ và /sn/. Bước 2: Bấm Micro đọc từng từ trong 3 Hộp Quà để mở khóa lần lượt toàn bộ bài học.
            </p>
          </div>
          <span class="badge" id="mic-capability-badge">Đang kiểm tra Micro...</span>
        </div>

        <!-- 1A: Hướng dẫn cặp âm /sl/ & /sn/ -->
        <div class="phonics-grid">
          <article class="panel phonics-card">
            <div class="phonics-header">
              <div>
                <div class="section-kicker" style="margin-bottom:2px;">Phát âm cặp phụ âm đầu 1</div>
                <h3 style="margin:0; font-size:1.125rem;">Âm ghép /sl/ — Luồng hơi trượt lên nướu</h3>
              </div>
              <span class="phonics-symbol">/sl/</span>
            </div>
            <ol class="step-list">
              <li class="step-item">
                <span class="step-num">B1</span>
                <span>Bắt đầu với âm <strong>/s/</strong>: đặt đầu lưỡi phía sau răng cửa, giữ khe hở nhỏ để luồng khí xì nhẹ ra ngoài.</span>
              </li>
              <li class="step-item">
                <span class="step-num">B2</span>
                <span>Chuyển sang âm <strong>/l/</strong>: nâng nhẹ đầu lưỡi chạm vào phần thịt của nướu trên gần vòm miệng để âm /l/ vang rõ.</span>
              </li>
            </ol>
            <div class="chip-row" aria-label="Từ mẫu âm /sl/">
              <button type="button" class="sound-chip" onclick="speakText('sleep')">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <strong>sleep</strong> <span class="ipa">/sliːp/</span>
              </button>
              <button type="button" class="sound-chip" onclick="speakText('slice')">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <strong>slice</strong> <span class="ipa">/slaɪs/</span>
              </button>
              <button type="button" class="sound-chip" onclick="speakText('slow')">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <strong>slow</strong> <span class="ipa">/sləʊ/</span>
              </button>
              <button type="button" class="sound-chip" onclick="speakText('slope')">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <strong>slope</strong> <span class="ipa">/sləʊp/</span>
              </button>
              <button type="button" class="sound-chip" onclick="speakText('slippery')">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <strong>slippery</strong> <span class="ipa">/ˈslɪpəri/</span>
              </button>
            </div>
          </article>

          <article class="panel phonics-card">
            <div class="phonics-header">
              <div>
                <div class="section-kicker" style="margin-bottom:2px; color:var(--tertiary);">Phát âm cặp phụ âm đầu 2</div>
                <h3 style="margin:0; font-size:1.125rem;">Âm ghép /sn/ — Chạm vòm miệng, thoát hơi mũi</h3>
              </div>
              <span class="phonics-symbol is-sky">/sn/</span>
            </div>
            <ol class="step-list">
              <li class="step-item">
                <span class="step-num" style="color:var(--tertiary);">B1</span>
                <span>Bắt đầu với âm <strong>/s/</strong>: đặt lưỡi sau răng cửa trên, thổi luồng khí nhẹ tạo tiếng xì /s/.</span>
              </li>
              <li class="step-item">
                <span class="step-num" style="color:var(--tertiary);">B2</span>
                <span>Chuyển sang âm <strong>/n/</strong>: đưa lưỡi về phía trước áp vào phần trên của miệng (gần vòm miệng) cho hơi rung nhẹ qua mũi.</span>
              </li>
            </ol>
            <div class="chip-row" aria-label="Từ mẫu âm /sn/">
              <button type="button" class="sound-chip" onclick="speakText('snow')">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <strong>snow</strong> <span class="ipa">/snəʊ/</span>
              </button>
              <button type="button" class="sound-chip" onclick="speakText('snack')">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <strong>snack</strong> <span class="ipa">/snæk/</span>
              </button>
              <button type="button" class="sound-chip" onclick="speakText('sneakers')">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <strong>sneakers</strong> <span class="ipa">/ˈsniːkərz/</span>
              </button>
              <button type="button" class="sound-chip" onclick="speakText('sneeze')">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <strong>sneeze</strong> <span class="ipa">/sniːz/</span>
              </button>
              <button type="button" class="sound-chip" onclick="speakText('snake')">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <strong>snake</strong> <span class="ipa">/sneɪk/</span>
              </button>
            </div>
          </article>
        </div>

        <!-- 1B: Speaking Unlock Challenge -->
        <div class="panel" style="display:grid; gap: var(--space-lg);">
          <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:var(--space-sm);">
            <div>
              <div class="section-kicker">Nhiệm vụ bắt buộc · Đọc to để mở khóa</div>
              <h3 style="margin:0; font-size:1.25rem;">3 Hộp Quà Phát Âm Mở Khóa Tuần Tự</h3>
            </div>
            <span class="badge badge-brass" id="vocab-stage-status">Hộp quà 1 / 3</span>
          </div>

          <div class="stage-tabs" id="vocab-stage-tabs" role="tablist" aria-label="Chọn hộp quà từ vựng"></div>

          <div class="word-track" id="vocab-word-track" aria-label="Danh sách từ trong hộp quà"></div>

          <div class="speak-stage-card">
            <!-- Left: Vocab info -->
            <div class="panel-low" style="display:flex; flex-direction:column; justify-content:space-between; gap: var(--space-md);">
              <div>
                <div style="display:flex; align-items:center; justify-content:space-between; gap: var(--space-sm); margin-bottom: var(--space-sm);">
                  <span class="badge" id="card-pos-badge">(adj)</span>
                  <span class="badge badge-mint" id="card-lock-badge">Đang luyện</span>
                </div>
                <h4 class="vocab-focus-word" id="card-word">majestic</h4>
                <div class="vocab-meta-line">
                  <span class="ipa-tag" id="card-ipa">/məˈdʒestɪk/</span>
                  <button type="button" class="btn btn-sm btn-sky" onclick="speakCurrentVocab()">
                    <i data-lucide="volume-2" width="15" height="15"></i>
                    <span>Nghe mẫu chậm</span>
                  </button>
                </div>
                <p class="vocab-meaning" id="card-meaning">uy nghi, tráng lệ, hùng vĩ</p>
                <div class="vocab-example">
                  <p id="card-example-en">We flew over a majestic mountain.</p>
                  <p class="vi-trans" id="card-example-vi">Chúng tôi bay qua một ngọn núi hùng vĩ.</p>
                  <button type="button" class="btn btn-sm" style="margin-top: var(--space-sm);" onclick="speakCurrentExample()">
                    <i data-lucide="play" width="14" height="14"></i>
                    <span>Nghe cả câu ví dụ</span>
                  </button>
                </div>
              </div>
              <div style="font-size: 0.8125rem; color: var(--on-surface-variant);" id="card-pron-tip">
                Mẹo đọc: Nhấn trọng âm vào âm tiết thứ 2 (/dʒes/), bật nhẹ âm /tɪk/ ở cuối.
              </div>
            </div>

            <!-- Right: Mandatory Mic Studio -->
            <div class="mic-studio-box">
              <div>
                <div class="section-kicker" style="margin-bottom:4px;">Kiểm tra giọng nói mở khóa</div>
                <div style="font-size:0.9rem; color:var(--on-surface-variant);">
                  Bấm nút Micro bên dưới và đọc rõ từ <strong id="mic-target-word" style="color:var(--primary);">majestic</strong>. Khi đạt yêu cầu, nút <strong>Qua từ tiếp theo</strong> sẽ tự động mở khóa.
                </div>
              </div>

              <div class="mic-wave" id="mic-wave" aria-hidden="true">
                <div class="mic-bar"></div><div class="mic-bar"></div><div class="mic-bar"></div>
                <div class="mic-bar"></div><div class="mic-bar"></div><div class="mic-bar"></div>
                <div class="mic-bar"></div><div class="mic-bar"></div><div class="mic-bar"></div>
                <div class="mic-bar"></div><div class="mic-bar"></div><div class="mic-bar"></div>
              </div>

              <div class="mic-feedback" id="mic-feedback" role="status" aria-live="polite">
                <i data-lucide="info" width="16" height="16"></i>
                <span>Nhấn “Bấm Micro để đọc” và phát âm to, rõ ràng từ tiếng Anh bên trái.</span>
              </div>

              <div id="mic-playback-row" style="display:none; gap: var(--space-sm); flex-wrap:wrap;">
                <button type="button" class="btn btn-sm" id="btn-play-recording" onclick="playLastRecording()">
                  <i data-lucide="headphones" width="15" height="15"></i>
                  <span>Nghe lại giọng của em</span>
                </button>
                <button type="button" class="btn btn-sm btn-mint" id="btn-confirm-recording" onclick="confirmFallbackUnlock()">
                  <i data-lucide="check-circle-2" width="15" height="15"></i>
                  <span>Xác nhận đã đọc chuẩn &amp; Mở khóa</span>
                </button>
              </div>

              <div style="display:flex; flex-wrap:wrap; gap: var(--space-sm);">
                <button type="button" class="btn btn-primary" style="flex:1 1 180px;" id="btn-mic-record" onclick="startMicCheck()">
                  <i data-lucide="mic" width="17" height="17"></i>
                  <span>Bấm Micro để đọc</span>
                </button>
                <button type="button" class="btn" id="btn-vocab-next" onclick="goToNextVocab()" disabled>
                  <span>Qua từ tiếp theo</span>
                  <i data-lucide="arrow-right" width="16" height="16"></i>
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- 1C: Full 21-word Unit 7 Reference Table + Word Formation -->
        <div class="panel-low" style="display:grid; gap: var(--space-md);">
          <div class="filter-row">
            <div>
              <div class="section-kicker" style="margin-bottom:2px;">Kho từ vựng đầy đủ theo tài liệu Unit 7</div>
              <h3 style="margin:0; font-size:1.125rem;">Tra cứu 21 Từ vựng trọng tâm &amp; Gia đình từ (Word Formation)</h3>
            </div>
            <div class="chip-row" role="group" aria-label="Lọc bảng từ vựng">
              <button type="button" class="btn btn-sm btn-toggle is-active" data-vfilter="all" onclick="filterVocabTable('all', this)">Tất cả (21)</button>
              <button type="button" class="btn btn-sm btn-toggle" data-vfilter="noun" onclick="filterVocabTable('noun', this)">Danh từ (n)</button>
              <button type="button" class="btn btn-sm btn-toggle" data-vfilter="verb" onclick="filterVocabTable('verb', this)">Động từ (v)</button>
              <button type="button" class="btn btn-sm btn-toggle" data-vfilter="adj" onclick="filterVocabTable('adj', this)">Tính từ (adj)</button>
              <button type="button" class="btn btn-sm btn-toggle" data-vfilter="wf" onclick="filterVocabTable('wf', this)">Gia đình từ</button>
            </div>
          </div>
          <div class="table-wrap" id="vocab-ref-container"></div>
        </div>
      </section>

      <!-- ========================================================= -->
      <!-- PHẦN 2: NGỮ PHÁP — CÂU GIÁN TIẾP DẠNG CÂU HỎI YES/NO -->
      <!-- ========================================================= -->
      <section id="phan-2" class="section-block">
        <div class="section-head">
          <div>
            <div class="section-kicker">Phần 2 · Reported Speech (Yes / No Questions)</div>
            <h2 class="section-title">Câu gián tiếp dạng câu hỏi <em>Yes / No</em></h2>
            <p class="section-desc">
              Ghi nhớ công thức khung, bấm xem từng bước chuyển đổi trực tiếp → gián tiếp và phân biệt 2 ngoại lệ thường gặp trong đề thi lớp 9.
            </p>
          </div>
          <span class="badge badge-brass">Trọng tâm thi vào 10</span>
        </div>

        <!-- 2A: Formula blocks -->
        <div class="panel" style="display:grid; gap: var(--space-md);">
          <div class="section-kicker">Công thức tổng quát</div>
          <div class="formula-banner" aria-label="Công thức câu gián tiếp dạng Yes/No">
            <div class="f-block">
              <span class="f-block-label">Người hỏi + Động từ</span>
              <span class="f-block-code">S + asked (+ O) / wanted to know</span>
            </div>
            <span style="color:var(--on-surface-variant); font-weight:700;">+</span>
            <div class="f-block is-brass">
              <span class="f-block-label">Từ nối (liệu rằng)</span>
              <span class="f-block-code">if / whether</span>
            </div>
            <span style="color:var(--on-surface-variant); font-weight:700;">+</span>
            <div class="f-block is-sky">
              <span class="f-block-label">Bước 1: Đổi ngôi</span>
              <span class="f-block-code">S (chủ ngữ)</span>
            </div>
            <span style="color:var(--on-surface-variant); font-weight:700;">+</span>
            <div class="f-block is-brass">
              <span class="f-block-label">Bước 2: Lùi thì</span>
              <span class="f-block-code">V (quá khứ)</span>
            </div>
            <span style="color:var(--on-surface-variant); font-weight:700;">+</span>
            <div class="f-block is-mint">
              <span class="f-block-label">Bước 3: Thời gian / Nơi chốn</span>
              <span class="f-block-code">(…) .</span>
            </div>
          </div>

          <div class="tip-callout">
            <strong>Bí kíp Ms Thảo cho các bạn hay nhầm trật tự câu:</strong>
            <ul style="margin: var(--space-xs) 0 0 0; padding-left: var(--space-lg); color: var(--on-surface-variant);">
              <li>Thấy <code style="color:var(--primary);">Do / Does</code> ở đầu câu hỏi → <strong>BỎ do/does</strong>, lùi động từ chính sang <strong>V2/ed</strong>.</li>
              <li>Thấy <code style="color:var(--primary);">Did</code> ở đầu câu hỏi → <strong>BỎ did</strong>, đổi động từ chính sang <strong>had + V3/ed</strong>.</li>
              <li>Thấy <code style="color:var(--primary);">Am / Is / Are / Can / Will</code> ở đầu → Đưa ra <strong>SAU chủ ngữ</strong> rồi lùi thành <code style="color:var(--tertiary);">was/were / could / would</code>.</li>
              <li>Cuối câu gián tiếp luôn dùng <strong>dấu chấm (.)</strong>, tuyệt đối <strong>KHÔNG</strong> giữ dấu chấm hỏi (?).</li>
            </ul>
          </div>
        </div>

        <!-- 2B: Interactive 3-Step Transformer -->
        <div class="panel transformer-box">
          <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:var(--space-sm);">
            <div>
              <div class="section-kicker" style="margin-bottom:2px;">Mô phỏng trực quan</div>
              <h3 style="margin:0; font-size:1.2rem;">Xem từng bước biến đổi câu trực tiếp → gián tiếp</h3>
            </div>
            <div class="chip-row" id="grammar-example-picker"></div>
          </div>

          <div class="sentence-stage">
            <div style="display:flex; flex-wrap:wrap; justify-content:space-between; gap:var(--space-sm); align-items:center;">
              <span class="badge" id="step-badge">Câu gốc trực tiếp</span>
              <button type="button" class="btn btn-sm" onclick="speakGrammarStep()">
                <i data-lucide="volume-2" width="14" height="14"></i>
                <span>Nghe câu này</span>
              </button>
            </div>
            <div class="sentence-big" id="transformer-sentence"></div>
            <div style="font-size:0.9rem; color:var(--on-surface-variant);" id="transformer-explain"></div>
          </div>

          <div class="chip-row" role="group" aria-label="Chọn bước biến đổi">
            <button type="button" class="btn btn-sm btn-toggle is-active" data-gstep="0" onclick="setGrammarStep(0)">0. Câu trực tiếp</button>
            <button type="button" class="btn btn-sm btn-toggle" data-gstep="1" onclick="setGrammarStep(1)">Bước 1: Đổi ngôi &amp; thêm if/whether</button>
            <button type="button" class="btn btn-sm btn-toggle" data-gstep="2" onclick="setGrammarStep(2)">Bước 2: Bỏ trợ động từ &amp; Lùi thì</button>
            <button type="button" class="btn btn-sm btn-toggle" data-gstep="3" onclick="setGrammarStep(3)">Bước 3: Đổi thời gian / nơi chốn &amp; dấu chấm</button>
          </div>
        </div>

        <!-- 3 Reference Tables -->
        <div class="grammar-3col">
          <article class="panel-low">
            <div class="section-kicker" style="color:var(--tertiary);">Bước 1 · Đổi ngôi</div>
            <h3 style="margin:0 0 var(--space-sm) 0; font-size:1.1rem;">Đại từ &amp; Sở hữu</h3>
            <div class="table-wrap">
              <table>
                <thead><tr><th>Trực tiếp</th><th>Gián tiếp</th></tr></thead>
                <tbody>
                  <tr><td><code>I</code> / <code>me</code> / <code>my</code> / <code>mine</code></td><td><code>he, she</code> / <code>him, her</code> / <code>his, her</code> / <code>his, hers</code></td></tr>
                  <tr><td><code>we</code> / <code>us</code> / <code>our</code> / <code>ours</code></td><td><code>we, they</code> / <code>us, them</code> / <code>our, their</code> / <code>ours, theirs</code></td></tr>
                  <tr><td><code>you</code> (chủ ngữ / tân ngữ)</td><td><code>I, he, she, we, they</code> / <code>me, him, her, us, them</code></td></tr>
                  <tr><td><code>your</code> / <code>yours</code></td><td><code>my, his, her, our, their</code> / <code>mine, his, hers…</code></td></tr>
                  <tr><td><code>yourself</code> / <code>myself</code> / <code>ourselves</code></td><td><code>myself, herself…</code> / <code>herself, himself</code> / <code>themselves</code></td></tr>
                </tbody>
              </table>
            </div>
          </article>

          <article class="panel-low">
            <div class="section-kicker" style="color:var(--primary);">Bước 2 · Lùi thì</div>
            <h3 style="margin:0 0 var(--space-sm) 0; font-size:1.1rem;">Quy tắc lùi một thì</h3>
            <div class="table-wrap">
              <table>
                <thead><tr><th>Thì trực tiếp</th><th>Thì gián tiếp</th></tr></thead>
                <tbody>
                  <tr><td>Hiện tại đơn (<code>V/Vs/es</code>)</td><td>Quá khứ đơn (<code>V2/ed</code>)</td></tr>
                  <tr><td>Hiện tại tiếp diễn (<code>am/is/are + V-ing</code>)</td><td>Quá khứ tiếp diễn (<code>was/were + V-ing</code>)</td></tr>
                  <tr><td>Hiện tại hoàn thành (<code>have/has + V3/ed</code>)</td><td>Quá khứ hoàn thành (<code>had + V3/ed</code>)</td></tr>
                  <tr><td>Quá khứ đơn (<code>V2/ed / was/were</code>)</td><td>Quá khứ hoàn thành (<code>had + V3/ed / had been</code>)</td></tr>
                  <tr><td>Quá khứ tiếp diễn (<code>was/were + V-ing</code>)</td><td>QKHT tiếp diễn (<code>had been + V-ing</code>)</td></tr>
                  <tr><td><code>can</code> / <code>may</code> / <code>will</code></td><td><code>could</code> / <code>might</code> / <code>would</code></td></tr>
                </tbody>
              </table>
            </div>
          </article>

          <article class="panel-low">
            <div class="section-kicker" style="color:var(--positive);">Bước 3 · Mốc thời gian &amp; Nơi chốn</div>
            <h3 style="margin:0 0 var(--space-sm) 0; font-size:1.1rem;">Đổi trạng từ chỉ điểm</h3>
            <div class="table-wrap">
              <table>
                <thead><tr><th>Trực tiếp</th><th>Gián tiếp</th></tr></thead>
                <tbody>
                  <tr><td><code>today</code> / <code>tonight</code></td><td><code>that day</code> / <code>that night</code></td></tr>
                  <tr><td><code>now</code> / <code>at the moment</code></td><td><code>then</code> / <code>at that moment</code></td></tr>
                  <tr><td><code>tomorrow</code></td><td><code>the next day</code> / <code>the following day</code> / <code>the day after</code></td></tr>
                  <tr><td><code>yesterday</code></td><td><code>the day before</code> / <code>the previous day</code></td></tr>
                  <tr><td><code>ago</code></td><td><code>before</code></td></tr>
                  <tr><td><code>next + time</code> / <code>last + time</code></td><td><code>the following + time</code> / <code>the previous + time</code></td></tr>
                  <tr><td><code>here</code> / <code>this</code> / <code>these</code></td><td><code>there</code> / <code>that</code> / <code>those</code></td></tr>
                </tbody>
              </table>
            </div>
          </article>
        </div>

        <!-- 2C: Two Exceptions -->
        <div class="exceptions-grid">
          <article class="panel" style="border-color: color-mix(in srgb, var(--primary) 45%, transparent);">
            <div class="section-kicker" style="color:var(--primary);">Ngoại lệ 1 · Rất hay gặp</div>
            <h3 style="margin:0 0 var(--space-sm) 0; font-size:1.15rem;">Câu hỏi yêu cầu / nhờ vả lịch sự</h3>
            <p style="margin:0 0 var(--space-sm) 0; color:var(--on-surface-variant); font-size:0.9375rem;">
              Khi câu bắt đầu bằng <em>“Can you…?”</em>, <em>“Could you…?”</em>, <em>“Would you mind + V-ing…?”</em> mang nghĩa nhờ giúp đỡ, ta không dùng <code>if/whether</code> mà dùng:
            </p>
            <div class="observation-well" style="margin-bottom: var(--space-sm); font-family:var(--font-label); color:var(--primary);">
              S + asked + O + to + V-inf + (…)
            </div>
            <div style="font-size:0.9rem;">
              <div><strong>VD 1:</strong> He said: “Can you do me a favor?” → <em>He asked me <strong>to do</strong> him a favor.</em></div>
              <div style="margin-top:4px;"><strong>VD 2:</strong> She said: “Would you mind opening the door for me?” → <em>She asked me <strong>to open</strong> the door for her.</em></div>
            </div>
          </article>

          <article class="panel" style="border-color: color-mix(in srgb, var(--tertiary) 45%, transparent);">
            <div class="section-kicker" style="color:var(--tertiary);">Ngoại lệ 2 · Lưu ý khi làm bài</div>
            <h3 style="margin:0 0 var(--space-sm) 0; font-size:1.15rem;">Câu hỏi đuôi (Tag Questions)</h3>
            <p style="margin:0 0 var(--space-sm) 0; color:var(--on-surface-variant); font-size:0.9375rem;">
              Khi tường thuật câu hỏi đuôi (như <em>“..., wasn’t he?”</em>, <em>“..., isn’t he?”</em>), ta <strong>lược bỏ phần câu hỏi đuôi</strong> ở cuối rồi chuyển như câu hỏi <code>if/whether</code> (hoặc câu kể nếu mang ý khẳng định).
            </p>
            <div class="observation-well" style="margin-bottom: var(--space-sm); font-family:var(--font-label); color:var(--tertiary);">
              Bỏ phần đuôi → S + asked + if / whether + S + V (lùi thì)
            </div>
            <div style="font-size:0.9rem;">
              <div><strong>VD 1:</strong> My mother said: “He was a pilot, wasn’t he?” → <em>My mother asked <strong>if he had been</strong> a pilot.</em></div>
              <div style="margin-top:4px;"><strong>VD 2:</strong> We said: “He is a good doctor, isn’t he?” → <em>We said that he was a good doctor and assumed that he was.</em></div>
            </div>
          </article>
        </div>

        <!-- 2D: Quick Grammar Mini-Check -->
        <div class="panel-low" style="display:grid; gap: var(--space-md);">
          <div>
            <div class="section-kicker">Kiểm tra nhanh trước khi làm bài gõ</div>
            <h3 style="margin:0; font-size:1.15rem;">Chọn đáp án đúng cho 3 câu khởi động</h3>
          </div>
          <div class="mini-quiz-grid" id="mini-quiz-container"></div>
        </div>
      </section>

      <!-- ========================================================= -->
      <!-- PHẦN 3: THỰC HÀNH GÕ ĐÁP ÁN ("GÕ ĐẾN KHI ĐÚNG THÌ THÔI") -->
      <!-- ========================================================= -->
      <section id="phan-3" class="section-block">
        <div class="section-head">
          <div>
            <div class="section-kicker">Phần 3 · Practice Arena (Mastery Lock)</div>
            <h2 class="section-title">Thực hành gõ đáp án <em>đến khi đúng thì thôi</em></h2>
            <p class="section-desc">
              Em phải gõ chính xác đáp án của câu hiện tại mới mở khóa được nút qua câu kế tiếp. Đừng lo nếu sai — hệ thống sẽ phân tích lỗi và gợi ý từng bước bằng tiếng Việt để em tự sửa!
            </p>
          </div>
          <div class="mode-switch" role="tablist" aria-label="Chọn dạng bài tập gõ">
            <button type="button" class="btn btn-toggle is-active" id="tab-part-3a" onclick="switchPracticeMode('fill')">
              <i data-lucide="edit-3" width="16" height="16"></i>
              <span>3A. Điền từ Unit 7 (<span id="count-3a">0</span>/8)</span>
            </button>
            <button type="button" class="btn btn-toggle" id="tab-part-3b" onclick="switchPracticeMode('rewrite')">
              <i data-lucide="repeat" width="16" height="16"></i>
              <span>3B. Viết lại câu Yes/No (<span id="count-3b">0</span>/10)</span>
            </button>
          </div>
        </div>

        <div class="panel practice-card">
          <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:var(--space-sm);">
            <div class="question-rail" id="practice-rail" aria-label="Danh sách câu hỏi"></div>
            <span class="badge badge-brass" id="practice-current-badge">Câu 1 / 8</span>
          </div>

          <div class="prompt-well">
            <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:var(--space-sm);">
              <span class="section-kicker" id="practice-type-label" style="margin:0;">Bài tập điền từ / chia dạng từ</span>
              <button type="button" class="btn btn-sm" onclick="speakPracticePrompt()">
                <i data-lucide="volume-2" width="15" height="15"></i>
                <span>Nghe câu đề</span>
              </button>
            </div>
            <p class="prompt-en" id="practice-prompt-text"></p>
            <div class="starter-line" id="practice-starter-box" style="display:none;"></div>
            <div style="font-size:0.875rem; color:var(--on-surface-variant);" id="practice-subhint"></div>
          </div>

          <div class="input-group">
            <label for="practice-input" class="input-label" id="practice-input-label">Nhập đáp án tiếng Anh của em vào đây:</label>
            <div class="input-row">
              <input type="text" id="practice-input" class="text-input" autocomplete="off" spellcheck="false" onkeydown="handlePracticeKeydown(event)">
              <button type="button" class="btn btn-primary" id="btn-check-answer" onclick="checkPracticeAnswer()">
                <i data-lucide="check" width="16" height="16"></i>
                <span>Kiểm tra đáp án</span>
              </button>
              <button type="button" class="btn btn-mint" id="btn-next-question" onclick="goToNextPractice()" disabled>
                <span>Qua câu tiếp theo</span>
                <i data-lucide="arrow-right" width="16" height="16"></i>
              </button>
            </div>
          </div>

          <div class="diagnostic-box" id="practice-feedback" role="status" aria-live="polite">
            <div style="display:flex; align-items:center; gap:var(--space-sm); color:var(--on-surface-variant); font-size:0.9rem;">
              <i data-lucide="lightbulb" width="17" height="17"></i>
              <span>Gõ đáp án rồi bấm <strong>Kiểm tra đáp án</strong> (hoặc nhấn phím Enter). Nếu sai, gợi ý từng bước sẽ hiện tại đây.</span>
            </div>
          </div>
        </div>
      </section>

      <!-- COMPLETION SUMMARY & DOWNLOAD -->
      <section class="cert-panel" id="completion-panel" aria-label="Tổng kết kết quả học tập">
        <div style="display:flex; flex-wrap:wrap; justify-content:space-between; align-items:center; gap:var(--space-md);">
          <div>
            <div class="section-kicker" style="color:var(--primary);">Bảng thành tích Giáng Sinh · Ms Thảo</div>
            <h2 class="section-title" style="font-size:1.5rem;" id="cert-heading">Hành trình chinh phục Unit 7 đang diễn ra!</h2>
            <p class="section-desc" id="cert-desc">Hoàn thành tất cả từ vựng phát âm và 18 câu thực hành gõ đáp án để nhận phiếu tổng kết đầy đủ.</p>
          </div>
          <button type="button" class="btn btn-primary" onclick="downloadStudyReport()">
            <i data-lucide="download" width="16" height="16"></i>
            <span>Tải phiếu kết quả (.txt)</span>
          </button>
        </div>
      </section>

      <footer class="site-footer">
        <span>Bài tập Ms Thảo · Ôn tập Tiếng Anh lớp 9 (Unit 7: Natural Wonders of the World).</span>
        <span>Nguồn ngữ liệu: Bài tập chuyên sâu Tiếng Anh 9 — Unit 7 (Từ vựng, Phát âm /sl/-/sn/, Câu gián tiếp Yes/No).</span>
      </footer>
    </main>
  </div>

  <api-shim></api-shim>
  <script>
    // =========================================================================
    // 1. DATA DEFINITIONS (Backtick template literals for safe string escaping)
    // =========================================================================
    const VOCAB_STAGES = [
      {
        id: 0,
        title: `Hộp quà 1: Thiên nhiên & Kỳ quan`,
        subtitle: `6 từ miêu tả cảnh đẹp & sinh thái`,
        words: [
          {
            word: `majestic`,
            pos: `(adj)`,
            ipa: `/məˈdʒestɪk/`,
            meaning: `uy nghi, tráng lệ, hùng vĩ`,
            exEn: `We flew over a majestic mountain.`,
            exVi: `Chúng tôi bay qua một ngọn núi hùng vĩ.`,
            tip: `Nhấn trọng âm vào âm tiết 2 (/dʒes/), kết thúc bằng /tɪk/.`,
            alts: [`majestic`, `majesty`]
          },
          {
            word: `paradise`,
            pos: `(n)`,
            ipa: `/ˈpærədaɪs/`,
            meaning: `thiên đường, nơi đẹp tuyệt trần`,
            exEn: `The island is a paradise for nature lovers.`,
            exVi: `Hòn đảo là thiên đường cho những người yêu thiên nhiên.`,
            tip: `Nhấn âm tiết 1 (/pær/), đuôi -dise đọc là /daɪs/.`,
            alts: [`paradise`]
          },
          {
            word: `peak`,
            pos: `(n)`,
            ipa: `/piːk/`,
            meaning: `đỉnh, đỉnh núi`,
            exEn: `They finally reached the peak of the mountain.`,
            exVi: `Cuối cùng họ đã lên tới đỉnh núi.`,
            tip: `Âm /iː/ kéo dài nhẹ, bật âm /k/ rõ ở cuối.`,
            alts: [`peak`, `peek`, `pick`]
          },
          {
            word: `coral`,
            pos: `(n, adj)`,
            ipa: `/ˈkɒrəl/`,
            meaning: `san hô`,
            exEn: `We went diving on the coral reef.`,
            exVi: `Chúng tôi đi lặn ở rạn san hô.`,
            tip: `Đọc giống "co-rồ", nhấn âm đầu /ˈkɒ/.`,
            alts: [`coral`, `corals`]
          },
          {
            word: `biodiversity`,
            pos: `(n)`,
            ipa: `/ˌbaɪəʊdaɪˈvɜːrsəti/`,
            meaning: `sự đa dạng sinh học`,
            exEn: `We must protect the biodiversity of the rainforest.`,
            exVi: `Chúng ta phải bảo vệ sự đa dạng sinh học của rừng mưa.`,
            tip: `Tách thành 2 nhịp dễ đọc: bio (/baɪ-əʊ/) + diversity (/daɪ-vɜː-sə-ti/).`,
            alts: [`biodiversity`]
          },
          {
            word: `ecosystem`,
            pos: `(n)`,
            ipa: `/ˈiːkəʊsɪstəm/`,
            meaning: `hệ sinh thái`,
            exEn: `Pollution can harm the balanced ecosystem.`,
            exVi: `Ô nhiễm có thể gây hại cho hệ sinh thái cân bằng.`,
            tip: `Ghép "eco" (/ˈiːkəʊ/) + "system" (/ˈsɪstəm/).`,
            alts: [`ecosystem`, `ecosystems`]
          }
        ]
      },
      {
        id: 1,
        title: `Hộp quà 2: Du lịch & Bảo tồn`,
        subtitle: `6 từ trọng tâm về địa điểm & hành động`,
        words: [
          {
            word: `destination`,
            pos: `(n)`,
            ipa: `/ˌdestɪˈneɪʃn/`,
            meaning: `điểm đến`,
            exEn: `Ha Long Bay is a famous travel destination.`,
            exVi: `Vịnh Hạ Long là một điểm đến du lịch nổi tiếng.`,
            tip: `Nhấn vào âm "na" (/ˈneɪ/), đuôi -tion đọc là /ʃn/.`,
            alts: [`destination`, `destinations`]
          },
          {
            word: `access`,
            pos: `(n, v)`,
            ipa: `/ˈækses/`,
            meaning: `sự tiếp cận, sự đến được`,
            exEn: `Students must have access to good resources.`,
            exVi: `Học sinh phải được tiếp cận các nguồn tài liệu tốt.`,
            tip: `Âm đầu là /æ/ (a bẹt), nhấn âm tiết 1, âm cuối /s/.`,
            alts: [`access`]
          },
          {
            word: `annual`,
            pos: `(adj)`,
            ipa: `/ˈænjuəl/`,
            meaning: `(xảy ra) hằng năm`,
            exEn: `We have an annual meeting about nature protection.`,
            exVi: `Chúng tôi có cuộc họp thường niên về bảo vệ thiên nhiên.`,
            tip: `Đọc rõ âm /njuː/ ở giữa: /ˈænjuəl/.`,
            alts: [`annual`]
          },
          {
            word: `locate`,
            pos: `(v)`,
            ipa: `/ləʊˈkeɪt/`,
            meaning: `định vị, đặt ở, nằm ở`,
            exEn: `It is an island located off the coast.`,
            exVi: `Đó là một hòn đảo nằm ngoài khơi bờ biển.`,
            tip: `Nhấn âm tiết 2 (/keɪt/), có âm /t/ ở cuối.`,
            alts: [`locate`, `located`]
          },
          {
            word: `sustainable`,
            pos: `(adj)`,
            ipa: `/səˈsteɪnəbl/`,
            meaning: `bền vững`,
            exEn: `National parks are great examples of sustainable tourism.`,
            exVi: `Các vườn quốc gia là ví dụ tuyệt vời về du lịch bền vững.`,
            tip: `Nhấn âm tiết 2 (/steɪ/), đuôi -able đọc nhẹ /nəbl/.`,
            alts: [`sustainable`]
          },
          {
            word: `urgent`,
            pos: `(adj)`,
            ipa: `/ˈɜːrdʒənt/`,
            meaning: `gấp, khẩn cấp`,
            exEn: `They called an urgent meeting this evening.`,
            exVi: `Họ đã triệu tập một cuộc họp khẩn cấp tối nay.`,
            tip: `Âm đầu /ɜːr/ kéo nhẹ, âm giữa /dʒ/.`,
            alts: [`urgent`]
          }
        ]
      },
      {
        id: 2,
        title: `Hộp quà 3: Cặp âm Giáng Sinh /sl/ & /sn/`,
        subtitle: `6 từ luyện phát âm chuẩn cụm phụ âm đầu`,
        words: [
          {
            word: `snow`,
            pos: `(n)`,
            ipa: `/snəʊ/`,
            meaning: `tuyết`,
            exEn: `White snow covers the pine trees at Christmas.`,
            exVi: `Tuyết trắng phủ lên những cây thông vào dịp Giáng Sinh.`,
            tip: `Xì /s/ rồi chạm lưỡi tạo /n/ thật mượt, không đọc tách thành "sờ-nâu".`,
            alts: [`snow`, `no`, `snows`]
          },
          {
            word: `snack`,
            pos: `(n)`,
            ipa: `/snæk/`,
            meaning: `đồ ăn vặt, bữa ăn nhẹ`,
            exEn: `Let us prepare a warm snack for the trip.`,
            exVi: `Hãy chuẩn bị đồ ăn nhẹ ấm nóng cho chuyến đi.`,
            tip: `Ghép /sn/ + /æk/, bật âm /k/ rõ ở cuối.`,
            alts: [`snack`, `snacks`]
          },
          {
            word: `sneakers`,
            pos: `(n)`,
            ipa: `/ˈsniːkərz/`,
            meaning: `giày thể thao`,
            exEn: `She bought a new pair of sneakers for hiking.`,
            exVi: `Cô ấy mua một đôi giày thể thao mới để leo núi.`,
            tip: `Âm /sniː/ kéo dài nhẹ, nhấn ở âm đầu tiên.`,
            alts: [`sneakers`, `sneaker`]
          },
          {
            word: `sleep`,
            pos: `(v)`,
            ipa: `/sliːp/`,
            meaning: `ngủ`,
            exEn: `I could not sleep because of the wind outside.`,
            exVi: `Tôi không thể ngủ vì tiếng gió bên ngoài.`,
            tip: `Âm /s/ nối liền sang /l/ (lưỡi chạm nướu trên), khép môi âm /p/.`,
            alts: [`sleep`, `sleeps`]
          },
          {
            word: `slow`,
            pos: `(adj)`,
            ipa: `/sləʊ/`,
            meaning: `chậm`,
            exEn: `Walk slow on the icy mountain path.`,
            exVi: `Hãy bước chậm trên con đường núi đóng băng.`,
            tip: `Cụm /sl/ giữ chắc đầu lưỡi trước khi tròn môi âm /əʊ/.`,
            alts: [`slow`, `slowly`]
          },
          {
            word: `slope`,
            pos: `(n, v)`,
            ipa: `/sləʊp/`,
            meaning: `dốc, con dốc`,
            exEn: `The car climbed the slippery slope carefully.`,
            exVi: `Chiếc xe leo lên con dốc trơn trượt một cách cẩn thận.`,
            tip: `Giống âm "slow" nhưng khép môi bật nhẹ âm /p/ ở cuối.`,
            alts: [`slope`, `slopes`]
          }
        ]
      }
    ];

    const FULL_VOCAB_LIST = [
      { word: `access`, pos: `noun`, posLabel: `(n)`, ipa: `/ˈækses/`, meaning: `sự tiếp cận, sự đến được`, wf: `accessible (adj), inaccessible (adj), accessibility (n)` },
      { word: `annual`, pos: `adj`, posLabel: `(adj)`, ipa: `/ˈænjuəl/`, meaning: `(xảy ra) hằng năm`, wf: `annually (adv), annual (n)` },
      { word: `biodiversity`, pos: `noun`, posLabel: `(n)`, ipa: `/ˌbaɪəʊdaɪˈvɜːrsəti/`, meaning: `sự đa dạng sinh học`, wf: `diverse (adj), diversity (n)` },
      { word: `coral`, pos: `noun`, posLabel: `(n, adj)`, ipa: `/ˈkɒrəl/`, meaning: `san hô`, wf: `coral reef (n.phr)` },
      { word: `crazy about`, pos: `adj`, posLabel: `(adj)`, ipa: `/ˈkreɪzi əˈbaʊt/`, meaning: `thích mê, say mê`, wf: `crazily (adv)` },
      { word: `destination`, pos: `noun`, posLabel: `(n)`, ipa: `/ˌdestɪˈneɪʃn/`, meaning: `điểm đến`, wf: `travel destination (n.phr)` },
      { word: `ecosystem`, pos: `noun`, posLabel: `(n)`, ipa: `/ˈiːkəʊsɪstəm/`, meaning: `hệ sinh thái`, wf: `ecological (adj)` },
      { word: `feature`, pos: `noun`, posLabel: `(n)`, ipa: `/ˈfiːtʃər/`, meaning: `đặc điểm, đặc trưng`, wf: `feature (v)` },
      { word: `locate`, pos: `verb`, posLabel: `(v)`, ipa: `/ləʊˈkeɪt/`, meaning: `định vị, đặt ở`, wf: `location (n), locative (adj)` },
      { word: `location`, pos: `noun`, posLabel: `(n)`, ipa: `/ləʊˈkeɪʃn/`, meaning: `địa điểm, nơi chốn`, wf: `locate (v)` },
      { word: `majestic`, pos: `adj`, posLabel: `(adj)`, ipa: `/məˈdʒestɪk/`, meaning: `uy nghi, tráng lệ`, wf: `majesty (n)` },
      { word: `occur`, pos: `verb`, posLabel: `(v)`, ipa: `/əˈkɜːr/`, meaning: `xảy ra`, wf: `occurrence (n)` },
      { word: `paradise`, pos: `noun`, posLabel: `(n)`, ipa: `/ˈpærədaɪs/`, meaning: `thiên đường, nơi đẹp tuyệt trần`, wf: `—` },
      { word: `peak`, pos: `noun`, posLabel: `(n)`, ipa: `/piːk/`, meaning: `đỉnh, đỉnh núi`, wf: `—` },
      { word: `permission`, pos: `noun`, posLabel: `(n)`, ipa: `/pərˈmɪʃn/`, meaning: `sự cho phép`, wf: `permit (v), permissible (adj), permissive (adj)` },
      { word: `permit`, pos: `verb`, posLabel: `(v)`, ipa: `/pərˈmɪt/`, meaning: `cho phép`, wf: `permission (n)` },
      { word: `possess`, pos: `verb`, posLabel: `(v)`, ipa: `/pəˈzes/`, meaning: `có, sở hữu`, wf: `possession (n), possessive (adj/n), possessively (adv)` },
      { word: `support`, pos: `verb`, posLabel: `(v, n)`, ipa: `/səˈpɔːrt/`, meaning: `ủng hộ, sự ủng hộ`, wf: `supporter (n), supportive (adj)` },
      { word: `sustainable`, pos: `adj`, posLabel: `(adj)`, ipa: `/səˈsteɪnəbl/`, meaning: `bền vững`, wf: `sustain (v), sustainability (n)` },
      { word: `travel destination`, pos: `noun`, posLabel: `(n.phr)`, ipa: `/ˈtrævl ˌdestɪˈneɪʃn/`, meaning: `điểm đến du lịch`, wf: `destination (n)` },
      { word: `urgent`, pos: `adj`, posLabel: `(adj)`, ipa: `/ˈɜːrdʒənt/`, meaning: `gấp, khẩn cấp`, wf: `urgency (n), urgently (adv)` }
    ];

    const GRAMMAR_EXAMPLES = [
      {
        label: `Hiện tại đơn`,
        speech: `He said, Do you know her? He asked if I knew her.`,
        steps: [
          {
            badge: `Câu gốc trực tiếp`,
            html: `He said: “Do <span class="hl-sky">you</span> <span class="hl-brass">know</span> her?”`,
            explain: `Nhận diện đây là câu hỏi Yes/No thì Hiện tại đơn (bắt đầu bằng trợ động từ Do).`
          },
          {
            badge: `Bước 1: Đổi ngôi & thêm if/whether`,
            html: `He asked <span class="hl-brass">if</span> <span class="hl-sky">I</span> (know) her?`,
            explain: `Thêm "if" (hoặc "whether") sau động từ tường thuật. Ngôi "you" (người nghe là tôi) đổi thành "I".`
          },
          {
            badge: `Bước 2: Bỏ Do & Lùi thì`,
            html: `He asked <span class="hl-brass">if</span> <span class="hl-sky">I</span> <span class="hl-brass">knew</span> her?`,
            explain: `Bỏ trợ động từ "Do". Động từ "know" ở Hiện tại đơn lùi về Quá khứ đơn là "knew".`
          },
          {
            badge: `Bước 3: Hoàn chỉnh & Dấu chấm`,
            html: `He asked if <span class="hl-sky">I</span> <span class="hl-brass">knew</span> her<span class="hl-mint">.</span>`,
            explain: `Bỏ dấu ngoặc kép và đổi dấu chấm hỏi (?) thành dấu chấm (.). Câu hoàn chỉnh!`
          }
        ]
      },
      {
        label: `Quá khứ đơn + yesterday`,
        speech: `Mom said, Was he at home yesterday? Mom asked me if he had been at home the previous day.`,
        steps: [
          {
            badge: `Câu gốc trực tiếp`,
            html: `Mom said: “<span class="hl-brass">Was</span> he at home <span class="hl-mint">yesterday</span>?”`,
            explain: `Câu hỏi Yes/No dùng tobe Quá khứ đơn "Was" đảo lên đầu và có trạng từ "yesterday".`
          },
          {
            badge: `Bước 1: Thêm if & xếp lại chủ ngữ`,
            html: `Mom asked me <span class="hl-brass">if</span> <span class="hl-sky">he</span> (was) at home <span class="hl-mint">yesterday</span>?`,
            explain: `Thêm "if" sau "Mom asked me". Ngôi "he" là ngôi thứ 3 nên giữ nguyên, đưa "he" lên trước động từ.`
          },
          {
            badge: `Bước 2: Lùi thì Quá khứ đơn → QKHT`,
            html: `Mom asked me if <span class="hl-sky">he</span> <span class="hl-brass">had been</span> at home <span class="hl-mint">yesterday</span>?`,
            explain: `"Was" (Quá khứ đơn) lùi một thì về Quá khứ hoàn thành thành "had been".`
          },
          {
            badge: `Bước 3: Đổi yesterday & Dấu chấm`,
            html: `Mom asked me if he <span class="hl-brass">had been</span> at home <span class="hl-mint">the previous day.</span>`,
            explain: `"yesterday" đổi thành "the previous day" (hoặc "the day before") và kết thúc bằng dấu chấm.`
          }
        ]
      },
      {
        label: `Hiện tại tiếp diễn`,
        speech: `She said, Is Lan running? She asked me if Lan was running.`,
        steps: [
          {
            badge: `Câu gốc trực tiếp`,
            html: `She said: “<span class="hl-brass">Is</span> <span class="hl-sky">Lan</span> <span class="hl-brass">running</span>?”`,
            explain: `Câu hỏi thì Hiện tại tiếp diễn có "Is" đảo lên trước chủ ngữ "Lan".`
          },
          {
            badge: `Bước 1: Thêm if & đưa Lan lên trước`,
            html: `She asked me <span class="hl-brass">if</span> <span class="hl-sky">Lan</span> (is running)?`,
            explain: `Thêm "if" và bỏ thế đảo ngữ: đưa tên riêng "Lan" lên trước động từ tobe.`
          },
          {
            badge: `Bước 2: Lùi thì HT tiếp diễn → QK tiếp diễn`,
            html: `She asked me if <span class="hl-sky">Lan</span> <span class="hl-brass">was running</span>?`,
            explain: `"is running" lùi về Quá khứ tiếp diễn thành "was running".`
          },
          {
            badge: `Bước 3: Hoàn chỉnh & Dấu chấm`,
            html: `She asked me if <span class="hl-sky">Lan</span> <span class="hl-brass">was running</span><span class="hl-mint">.</span>`,
            explain: `Bỏ dấu chấm hỏi (?) và thay bằng dấu chấm (.).`
          }
        ]
      },
      {
        label: `Động từ khuyết thiếu will`,
        speech: `She said, Will he come home? She asked if he would come home.`,
        steps: [
          {
            badge: `Câu gốc trực tiếp`,
            html: `She said: “<span class="hl-brass">Will</span> <span class="hl-sky">he</span> come home?”`,
            explain: `Câu hỏi dùng động từ khuyết thiếu "Will" đứng đầu câu.`
          },
          {
            badge: `Bước 1: Thêm if & đưa he lên trước`,
            html: `She asked <span class="hl-brass">if</span> <span class="hl-sky">he</span> (will) come home?`,
            explain: `Thêm "if" (hoặc "whether") và đưa chủ ngữ "he" đứng ngay sau "if".`
          },
          {
            badge: `Bước 2: Lùi thì will → would`,
            html: `She asked if <span class="hl-sky">he</span> <span class="hl-brass">would come</span> home?`,
            explain: `Động từ khuyết thiếu "will" lùi thành "would", động từ sau "would" giữ nguyên mẫu "come".`
          },
          {
            badge: `Bước 3: Hoàn chỉnh & Dấu chấm`,
            html: `She asked if he <span class="hl-brass">would come</span> home<span class="hl-mint">.</span>`,
            explain: `Đổi dấu hỏi thành dấu chấm. Hoàn thành chuyển câu!`
          }
        ]
      }
    ];

    const MINI_QUIZ = [
      {
        id: 0,
        q: `1. The worker asked the manager if he ____ the promotion the following month.`,
        options: [
          { text: `A. will receive`, ok: false, msg: `Chưa đúng! Có "the following month" là câu gián tiếp, phải lùi "will" thành "would".` },
          { text: `B. would receive`, ok: true, msg: `Chính xác! "will" lùi thì thành "would" khi đi với "the following month".` },
          { text: `C. have received`, ok: false, msg: `Chưa đúng! Thì hiện tại hoàn thành không lùi và không hợp với tương lai gián tiếp.` }
        ]
      },
      {
        id: 1,
        q: `2. She wondered whether I ____ home late the night before.`,
        options: [
          { text: `A. had come`, ok: true, msg: `Chuẩn rồi! "the night before" gốc là "last night" (QKĐ), lùi thành QKHT "had come".` },
          { text: `B. have come`, ok: false, msg: `Chưa đúng! Trong câu gián tiếp động từ phải lùi về quá khứ.` },
          { text: `C. was coming`, ok: false, msg: `Chưa đúng! Gốc là "Did you come ... last night?" nên lùi về "had come".` }
        ]
      },
      {
        id: 2,
        q: `3. He said: “Can you do me a favor?” → Câu tường thuật đúng là:`,
        options: [
          { text: `A. He asked me if I can do him a favor.`, ok: false, msg: `Chưa đúng! Đây là câu nhờ vả lịch sự (Ngoại lệ 1) và "can" cũng chưa lùi.` },
          { text: `B. He asked me to do him a favor.`, ok: true, msg: `Tuyệt vời! Câu yêu cầu lịch sự dùng công thức: S + asked + O + to + V-inf.` },
          { text: `C. He asked me doing him a favor.`, ok: false, msg: `Chưa đúng! Sau "asked + O" dùng "to + V-inf", không dùng V-ing.` }
        ]
      }
    ];

    const FILL_EXERCISES = [
      {
        id: `f1`,
        prompt: `We went hiking to the top of a mountain in Sa Pa and were rewarded with a _____________ view.`,
        subhint: `Từ cần điền mang nghĩa: uy nghi, tráng lệ (tính từ trong Unit 7).`,
        answer: `majestic`,
        accepted: [`majestic`],
        hints: [
          `Gợi ý 1 (Từ loại & Nghĩa): Đứng trước danh từ "view" cần một tính từ (adj) có nghĩa "uy nghi, tráng lệ".`,
          `Gợi ý 2 (Khung chữ): m _ _ _ _ _ _ c (8 chữ cái).`,
          `Gợi ý 3 (Mở đầu): Từ bắt đầu bằng "maj..." (majestic).`
        ]
      },
      {
        id: `f2`,
        prompt: `It’s important to _____________ the impact of your actions on the environment.`,
        subhint: `Từ cần điền mang nghĩa: cân nhắc, xem xét (động từ nguyên mẫu sau "to").`,
        answer: `consider`,
        accepted: [`consider`],
        hints: [
          `Gợi ý 1 (Từ loại & Nghĩa): Sau "It's important to..." là động từ nguyên mẫu mang nghĩa "cân nhắc, suy nghĩ kỹ".`,
          `Gợi ý 2 (Khung chữ): c _ _ _ _ _ _ r (8 chữ cái).`,
          `Gợi ý 3 (Mở đầu): Từ bắt đầu bằng "cons..." (consider).`
        ]
      },
      {
        id: `f3`,
        prompt: `The boss called for an immediate meeting to discuss a(n) _____________ matter.`,
        subhint: `Từ cần điền mang nghĩa: gấp, khẩn cấp (tính từ trong Unit 7).`,
        answer: `urgent`,
        accepted: [`urgent`],
        hints: [
          `Gợi ý 1 (Từ loại & Nghĩa): Tính từ bổ nghĩa cho "matter" (vấn đề), nghĩa là "gấp, khẩn cấp".`,
          `Gợi ý 2 (Khung chữ): u _ _ _ _ t (6 chữ cái).`,
          `Gợi ý 3 (Mở đầu): Từ bắt đầu bằng "urg..." (urgent).`
        ]
      },
      {
        id: `f4`,
        prompt: `After a challenging climb, they finally reached the _____________ of the mountain.`,
        subhint: `Từ cần điền mang nghĩa: đỉnh, đỉnh núi (danh từ 4 chữ cái).`,
        answer: `peak`,
        accepted: [`peak`],
        hints: [
          `Gợi ý 1 (Từ loại & Nghĩa): Danh từ chỉ "đỉnh núi" đi sau mạo từ "the".`,
          `Gợi ý 2 (Khung chữ): p _ _ k (4 chữ cái).`,
          `Gợi ý 3 (Mở đầu): Từ bắt đầu bằng "pe..." (peak).`
        ]
      },
      {
        id: `f5`,
        prompt: `The lunar eclipse will _____________ tonight, so be sure to look up at the sky.`,
        subhint: `Từ cần điền mang nghĩa: xảy ra, diễn ra (động từ nguyên mẫu sau "will").`,
        answer: `occur`,
        accepted: [`occur`],
        hints: [
          `Gợi ý 1 (Từ loại & Nghĩa): Sau "will" cần động từ nguyên mẫu nghĩa là "xảy ra".`,
          `Gợi ý 2 (Khung chữ): o _ _ _ r (5 chữ cái).`,
          `Gợi ý 3 (Mở đầu): Từ bắt đầu bằng "occ..." (occur).`
        ]
      },
      {
        id: `f6`,
        prompt: `The country’s _____________ of diverse natural landscapes makes it a paradise for nature lovers. (possess)`,
        subhint: `Chia dạng từ của "possess" để tạo thành Danh từ đứng sau sở hữu cách "The country's".`,
        answer: `possession`,
        accepted: [`possession`],
        rootWord: `possess`,
        hints: [
          `Gợi ý 1 (Word Formation): Sau sở hữu cách "The country's" phải là một Danh từ (sự sở hữu).`,
          `Gợi ý 2 (Cấu tạo từ): Bỏ quy tắc động từ "possess", thêm hậu tố "-ion" → p _ _ _ _ _ _ _ _ n (10 chữ cái).`,
          `Gợi ý 3 (Mở đầu): Bắt đầu bằng "possess..." + "ion".`
        ]
      },
      {
        id: `f7`,
        prompt: `The coach gave the players _____________ to take a break during the intense training session. (permit)`,
        subhint: `Chia dạng từ của "permit" thành Danh từ (sự cho phép) đứng sau "gave the players".`,
        answer: `permission`,
        accepted: [`permission`],
        rootWord: `permit`,
        hints: [
          `Gợi ý 1 (Word Formation): Cụm "give someone + Danh từ" → cần danh từ của "permit" (sự cho phép).`,
          `Gợi ý 2 (Cấu tạo từ): Đổi chữ "t" ở cuối "permit" thành "-ssion" → p _ _ _ _ _ _ _ _ n.`,
          `Gợi ý 3 (Mở đầu): Bắt đầu bằng "permis..." (permission).`
        ]
      },
      {
        id: `f8`,
        prompt: `Conveniently _____________ near the beach, the hotel offers guests comfortable access to nature. (locate)`,
        subhint: `Chia dạng từ của "locate" thành Phân từ bị động (nằm ở / được đặt ở).`,
        answer: `located`,
        accepted: [`located`],
        rootWord: `locate`,
        hints: [
          `Gợi ý 1 (Ngữ pháp rút gọn): Khách sạn "được đặt/nằm ở" gần bãi biển (nghĩa bị động) → dùng V3/ed của "locate".`,
          `Gợi ý 2 (Cấu tạo từ): Thêm "-d" vào cuối "locate" → l _ _ _ _ _ d (7 chữ cái).`,
          `Gợi ý 3 (Mở đầu): Từ đúng là "locat..." + "ed".`
        ]
      }
    ];

    const REWRITE_EXERCISES = [
      {
        id: `r1`,
        prompt: `“Did you finish your homework last night?”, my mother asked me.`,
        starter: `My mother wanted to know whether`,
        subhint: `Gõ phần tiếp theo sau chữ "whether" (nhớ lùi thì Did finish → had finished và đổi "last night").`,
        requireIfWhether: false,
        expectedKeywords: { pronoun: `I`, verb: `had finished`, time: `the night before` },
        sampleAnswer: `I had finished my homework the night before.`,
        accepted: [
          `i had finished my homework the night before`,
          `i had finished my homework the previous night`
        ],
        hints: [
          `Bước 1 (Đổi ngôi): "you" (mẹ hỏi tôi) → "I"; "your homework" → "my homework".`,
          `Bước 2 (Lùi thì): "Did ... finish" (Quá khứ đơn) → bỏ "did", lùi về Quá khứ hoàn thành: "had finished".`,
          `Bước 3 (Thời gian): "last night" → "the night before" (hoặc "the previous night"). Khung: I had finished ...`
        ]
      },
      {
        id: `r2`,
        prompt: `“Are there a hundred pupils in your class?”, Tom asked me.`,
        starter: `Tom asked me if`,
        subhint: `Gõ phần tiếp theo sau chữ "if" (nhớ đưa "there" lên trước, lùi "Are" và đổi "your").`,
        requireIfWhether: false,
        expectedKeywords: { pronoun: `my`, verb: `were`, time: `` },
        sampleAnswer: `there were a hundred pupils in my class.`,
        accepted: [
          `there were a hundred pupils in my class`
        ],
        hints: [
          `Bước 1 (Đổi trật tự & ngôi): Đưa "there" ra sau "if"; "your class" → "my class".`,
          `Bước 2 (Lùi thì): "Are" (Hiện tại đơn) → "were" (vì "a hundred pupils" là số nhiều).`,
          `Bước 3 (Hoàn chỉnh): there were a hundred pupils in my class.`
        ]
      },
      {
        id: `r3`,
        prompt: `“Will the government take action to protect nature?”, Mary asked Tim.`,
        starter: `Mary asked Tim whether`,
        subhint: `Gõ phần tiếp theo sau chữ "whether" (đưa chủ ngữ "the government" lên trước và lùi "Will").`,
        requireIfWhether: false,
        expectedKeywords: { pronoun: ``, verb: `would take`, time: `` },
        sampleAnswer: `the government would take action to protect nature.`,
        accepted: [
          `the government would take action to protect nature`
        ],
        hints: [
          `Bước 1 (Trật tự câu): Không đảo "Will" lên đầu, đưa "the government" lên ngay sau "whether".`,
          `Bước 2 (Lùi thì): "will" lùi thành "would", giữ nguyên động từ "take".`,
          `Bước 3 (Hoàn chỉnh): the government would take action to protect nature.`
        ]
      },
      {
        id: `r4`,
        prompt: `“Have you enjoyed the vacation here?”, Linda asked them.`,
        starter: `Linda wanted to know if`,
        subhint: `Gõ phần tiếp theo sau chữ "if" (Linda hỏi "them" → đổi "you", lùi "Have enjoyed" và đổi "here").`,
        requireIfWhether: false,
        expectedKeywords: { pronoun: `they`, verb: `had enjoyed`, time: `there` },
        sampleAnswer: `they had enjoyed the vacation there.`,
        accepted: [
          `they had enjoyed the vacation there`
        ],
        hints: [
          `Bước 1 (Đổi ngôi): Linda hỏi "them" (họ) nên "you" → "they".`,
          `Bước 2 (Lùi thì): "Have enjoyed" (Hiện tại hoàn thành) → "had enjoyed" (Quá khứ hoàn thành).`,
          `Bước 3 (Nơi chốn): "here" đổi thành "there". Khung: they had enjoyed ...`
        ]
      },
      {
        id: `r5`,
        prompt: `“Do you enjoy the facilities at my hotel?”, Ms. Lee asked us.`,
        starter: `Ms. Lee wanted to know whether`,
        subhint: `Gõ phần tiếp theo sau chữ "whether" (bỏ "Do", đổi "you" và "my", lùi "enjoy").`,
        requireIfWhether: false,
        expectedKeywords: { pronoun: `we`, verb: `enjoyed`, time: `` },
        sampleAnswer: `we enjoyed the facilities at her hotel.`,
        accepted: [
          `we enjoyed the facilities at her hotel`
        ],
        hints: [
          `Bước 1 (Đổi ngôi): Ms. Lee hỏi "us" nên "you" → "we"; "my hotel" (của cô Lee) → "her hotel".`,
          `Bước 2 (Lùi thì): Bỏ "Do", động từ "enjoy" lùi về Quá khứ đơn → "enjoyed".`,
          `Bước 3 (Hoàn chỉnh): we enjoyed the facilities at her hotel.`
        ]
      },
      {
        id: `r6`,
        prompt: `“Can we go to the Amazon Rainforest next summer vacation?”, the child asked his mother.`,
        starter: ``,
        subhint: `Viết lại CẢ CÂU hoàn chỉnh bắt đầu bằng "The child asked his mother if/whether..."`,
        requireIfWhether: true,
        expectedKeywords: { pronoun: `they`, verb: `could go`, time: `the next summer vacation` },
        sampleAnswer: `The child asked his mother if they could go to the Amazon Rainforest the next summer vacation.`,
        accepted: [
          `the child asked his mother if they could go to the amazon rainforest the next summer vacation`,
          `the child asked his mother whether they could go to the amazon rainforest the next summer vacation`,
          `the child asked his mother if they could go to the amazon rainforest the following summer vacation`,
          `the child asked his mother whether they could go to the amazon rainforest the following summer vacation`,
          `the child asked his mother if they could go to the amazon rainforest the summer vacation after`,
          `the child asked his mother whether they could go to the amazon rainforest the summer vacation after`
        ],
        hints: [
          `Bước 1 (Khung & Đổi ngôi): "The child asked his mother if/whether..." và đổi "we" → "they".`,
          `Bước 2 (Lùi thì): "Can ... go" → đưa "they" lên trước, lùi thành "could go".`,
          `Bước 3 (Thời gian): "next summer vacation" → "the next summer vacation" (hoặc "the following summer vacation").`
        ]
      },
      {
        id: `r7`,
        prompt: `“Is this butterfly species native to the area?”, the tourist asked him.`,
        starter: ``,
        subhint: `Viết lại CẢ CÂU hoàn chỉnh bắt đầu bằng "The tourist asked him if/whether..."`,
        requireIfWhether: true,
        expectedKeywords: { pronoun: ``, verb: `was`, time: `that` },
        sampleAnswer: `The tourist asked him if that butterfly species was native to the area.`,
        accepted: [
          `the tourist asked him if that butterfly species was native to the area`,
          `the tourist asked him whether that butterfly species was native to the area`
        ],
        hints: [
          `Bước 1 (Khung & Từ chỉ định): "The tourist asked him if..." và đổi "this butterfly species" → "that butterfly species".`,
          `Bước 2 (Lùi thì): Đưa chủ ngữ "that butterfly species" (số ít) lên trước, lùi "Is" → "was".`,
          `Bước 3 (Hoàn chỉnh): ... if that butterfly species was native to the area.`
        ]
      },
      {
        id: `r8`,
        prompt: `“Will you visit Ha Long Bay tomorrow?”, Tom asked his aunt.`,
        starter: ``,
        subhint: `Viết lại CẢ CÂU hoàn chỉnh bắt đầu bằng "Tom asked his aunt if/whether..."`,
        requireIfWhether: true,
        expectedKeywords: { pronoun: `she`, verb: `would visit`, time: `the next day` },
        sampleAnswer: `Tom asked his aunt if she would visit Ha Long Bay the next day.`,
        accepted: [
          `tom asked his aunt if she would visit ha long bay the next day`,
          `tom asked his aunt whether she would visit ha long bay the next day`,
          `tom asked his aunt if she would visit ha long bay the following day`,
          `tom asked his aunt whether she would visit ha long bay the following day`,
          `tom asked his aunt if she would visit ha long bay the day after`,
          `tom asked his aunt whether she would visit ha long bay the day after`
        ],
        hints: [
          `Bước 1 (Khung & Đổi ngôi): "Tom asked his aunt if..." (hỏi dì/cô → "you" đổi thành "she").`,
          `Bước 2 (Lùi thì): "Will ... visit" → "would visit".`,
          `Bước 3 (Thời gian): "tomorrow" → "the next day" / "the following day" / "the day after".`
        ]
      },
      {
        id: `r9`,
        prompt: `“Did you watch the news yesterday, My?”, John asked.`,
        starter: ``,
        subhint: `Viết lại CẢ CÂU hoàn chỉnh bắt đầu bằng "John asked My if/whether..."`,
        requireIfWhether: true,
        expectedKeywords: { pronoun: `she`, verb: `had watched`, time: `the day before` },
        sampleAnswer: `John asked My if she had watched the news the day before.`,
        accepted: [
          `john asked my if she had watched the news the day before`,
          `john asked my whether she had watched the news the day before`,
          `john asked my if she had watched the news the previous day`,
          `john asked my whether she had watched the news the previous day`
        ],
        hints: [
          `Bước 1 (Khung & Đổi ngôi): "John asked My if..." (hỏi bạn nữ tên My → "you" đổi thành "she").`,
          `Bước 2 (Lùi thì): Bỏ "Did", lùi "watch" (Quá khứ đơn) về Quá khứ hoàn thành → "had watched".`,
          `Bước 3 (Thời gian): "yesterday" → "the day before" (hoặc "the previous day").`
        ]
      },
      {
        id: `r10`,
        prompt: `“Are you coming to the party tonight?”, my friend asked me.`,
        starter: ``,
        subhint: `Viết lại CẢ CÂU hoàn chỉnh bắt đầu bằng "My friend asked me if/whether..."`,
        requireIfWhether: true,
        expectedKeywords: { pronoun: `I`, verb: `was coming`, time: `that night` },
        sampleAnswer: `My friend asked me if I was coming to the party that night.`,
        accepted: [
          `my friend asked me if i was coming to the party that night`,
          `my friend asked me whether i was coming to the party that night`
        ],
        hints: [
          `Bước 1 (Khung & Đổi ngôi): "My friend asked me if..." (hỏi tôi → "you" đổi thành "I").`,
          `Bước 2 (Lùi thì): "Are ... coming" (HTTD) → "was coming" (QKTD).`,
          `Bước 3 (Thời gian): "tonight" → "that night".`
        ]
      }
    ];

    // =========================================================================
    // 2. APPLICATION STATE & PERSISTENCE (notebookAppApi)
    // =========================================================================
    let appState = {
      unlockedVocabCount: 1, // 1..18 sequentially unlocked (number of words accessible; completed = count - 1, up to 18 when all done)
      completedVocabIds: [], // array of `stageId-wordIdx`
      activeStage: 0,
      activeWordIdx: 0,
      grammarStep: 0,
      grammarExampleIdx: 0,
      miniQuizSolved: [],
      practiceMode: `fill`,
      fillCurrentIdx: 0,
      fillSolvedIds: [],
      rewriteCurrentIdx: 0,
      rewriteSolvedIds: [],
      snowEnabled: true,
      sfxEnabled: true
    };

    let currentVocabFilter = `all`;
    let wrongAttemptsMap = {};
    let audioCtx = null;
    let musicTimer = null;
    let isMusicPlaying = false;
    let isListening = false;
    let activeRecognition = null;
    let mediaRecorder = null;
    let recordedChunks = [];
    let lastRecordingUrl = null;
    let micWaveInterval = null;
    let speechRecSupported = Boolean(window.SpeechRecognition || window.webkitSpeechRecognition);
    let speechRecFailedCount = 0;

    async function saveState() {
      try {
        if (window.notebookAppApi && typeof window.notebookAppApi.setAppState === `function`) {
          await window.notebookAppApi.setAppState(appState);
        }
      } catch (err) {
        // Ignore persistence errors in standalone preview
      }
    }

    async function loadState() {
      try {
        if (window.notebookAppApi && typeof window.notebookAppApi.getAppState === `function`) {
          const saved = await window.notebookAppApi.getAppState();
          if (saved && typeof saved === `object`) {
            appState = Object.assign({}, appState, saved);
          }
        }
      } catch (err) {
        // Use default state
      }
    }

    // =========================================================================
    // 3. WEB AUDIO SYNTHESIZER (SFX + CHRISTMAS MUSIC BOX)
    // =========================================================================
    function ensureAudioCtx() {
      if (!audioCtx) {
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        if (AudioContextClass) {
          audioCtx = new AudioContextClass();
        }
      }
      if (audioCtx && audioCtx.state === `suspended`) {
        audioCtx.resume().catch(function() {});
      }
      return audioCtx;
    }

    function playTone(freq, duration, type, gainVal, delay) {
      if (!appState.sfxEnabled) return;
      const ctx = ensureAudioCtx();
      if (!ctx) return;
      const now = ctx.currentTime + (delay || 0);
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = type || `sine`;
      osc.frequency.setValueAtTime(freq, now);
      gain.gain.setValueAtTime(0.001, now);
      gain.gain.exponentialRampToValueAtTime(gainVal || 0.12, now + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(now);
      osc.stop(now + duration + 0.02);
    }

    function playSuccessChime() {
      // Bright Christmas bell arpeggio (C5 - E5 - G5 - C6)
      playTone(523.25, 0.25, `triangle`, 0.12, 0);
      playTone(659.25, 0.25, `triangle`, 0.12, 0.08);
      playTone(783.99, 0.28, `triangle`, 0.12, 0.16);
      playTone(1046.5, 0.45, `sine`, 0.14, 0.24);
    }

    function playGentleError() {
      playTone(260, 0.16, `sine`, 0.09, 0);
      playTone(215, 0.22, `sine`, 0.09, 0.1);
    }

    function playClickPop() {
      playTone(640, 0.08, `sine`, 0.06, 0);
    }

    function toggleSfx() {
      appState.sfxEnabled = !appState.sfxEnabled;
      const btn = document.getElementById(`btn-sfx`);
      if (btn) {
        btn.classList.toggle(`is-active`, appState.sfxEnabled);
        btn.setAttribute(`aria-pressed`, String(appState.sfxEnabled));
        const span = btn.querySelector(`span`);
        if (span) span.textContent = appState.sfxEnabled ? `Âm thanh: Bật` : `Âm thanh: Tắt`;
      }
      if (appState.sfxEnabled) playClickPop();
      saveState();
    }

    // Gentle Christmas Music Box ("Jingle Bells" chorus in celesta sine/triangle)
    const JINGLE_NOTES = [
      [659.25, 0.26], [659.25, 0.26], [659.25, 0.52],
      [659.25, 0.26], [659.25, 0.26], [659.25, 0.52],
      [659.25, 0.26], [783.99, 0.26], [523.25, 0.36], [587.33, 0.18], [659.25, 0.9],
      [698.46, 0.26], [698.46, 0.26], [698.46, 0.36], [698.46, 0.18],
      [698.46, 0.26], [659.25, 0.26], [659.25, 0.26], [659.25, 0.14], [659.25, 0.14],
      [659.25, 0.26], [587.33, 0.26], [587.33, 0.26], [659.25, 0.26], [587.33, 0.48], [783.99, 0.52]
    ];
    let musicNoteIdx = 0;

    function stepMusicLoop() {
      if (!isMusicPlaying) return;
      const ctx = ensureAudioCtx();
      if (!ctx) return;
      const pair = JINGLE_NOTES[musicNoteIdx % JINGLE_NOTES.length];
      const freq = pair[0];
      const dur = pair[1];
      const now = ctx.currentTime;
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.type = `sine`;
      osc.frequency.setValueAtTime(freq, now);
      gain.gain.setValueAtTime(0.001, now);
      gain.gain.exponentialRampToValueAtTime(0.045, now + 0.02);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + dur * 1.15);
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.start(now);
      osc.stop(now + dur * 1.2);

      musicNoteIdx += 1;
      musicTimer = setTimeout(stepMusicLoop, dur * 1000);
    }

    function toggleMusic() {
      isMusicPlaying = !isMusicPlaying;
      const btn = document.getElementById(`btn-music`);
      if (btn) {
        btn.classList.toggle(`is-active`, isMusicPlaying);
        btn.setAttribute(`aria-pressed`, String(isMusicPlaying));
        const span = btn.querySelector(`span`);
        if (span) span.textContent = isMusicPlaying ? `Nhạc Giáng Sinh: Bật` : `Nhạc Giáng Sinh: Tắt`;
      }
      if (isMusicPlaying) {
        musicNoteIdx = 0;
        stepMusicLoop();
      } else if (musicTimer) {
        clearTimeout(musicTimer);
        musicTimer = null;
      }
    }

    // =========================================================================
    // 4. SNOWFALL CANVAS ANIMATION
    // =========================================================================
    let snowAnimId = null;
    let snowflakes = [];

    function initSnowCanvas() {
      const canvas = document.getElementById(`snow-canvas`);
      if (!canvas) return;
      const ctx = canvas.getContext(`2d`);
      if (!ctx) return;

      const styles = getComputedStyle(document.documentElement);
      const snowPrimary = styles.getPropertyValue(`--snow-color`).trim() || `rgba(242, 236, 225, 0.8)`;
      const snowAccent = styles.getPropertyValue(`--snow-color-soft`).trim() || `rgba(124, 196, 232, 0.5)`;

      function resize() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
      }
      resize();
      window.addEventListener(`resize`, resize);

      const count = 65;
      snowflakes = [];
      for (let i = 0; i < count; i++) {
        snowflakes.push({
          x: Math.random() * canvas.width,
          y: Math.random() * canvas.height,
          r: Math.random() * 2.4 + 1.0,
          vy: Math.random() * 0.75 + 0.35,
          vx: Math.random() * 0.4 - 0.2,
          phase: Math.random() * Math.PI * 2,
          isIce: i % 4 === 0
        });
      }

      function render() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        if (appState.snowEnabled) {
          for (let i = 0; i < snowflakes.length; i++) {
            const f = snowflakes[i];
            f.phase += 0.015;
            f.y += f.vy;
            f.x += f.vx + Math.sin(f.phase) * 0.25;
            if (f.y > canvas.height + 6) {
              f.y = -6;
              f.x = Math.random() * canvas.width;
            }
            if (f.x > canvas.width + 6) f.x = -6;
            if (f.x < -6) f.x = canvas.width + 6;
            ctx.beginPath();
            ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
            ctx.fillStyle = f.isIce ? snowAccent : snowPrimary;
            ctx.fill();
          }
        }
        snowAnimId = requestAnimationFrame(render);
      }
      if (snowAnimId) cancelAnimationFrame(snowAnimId);
      render();
    }

    function toggleSnow() {
      appState.snowEnabled = !appState.snowEnabled;
      const canvas = document.getElementById(`snow-canvas`);
      const btn = document.getElementById(`btn-snow`);
      if (canvas) canvas.classList.toggle(`is-hidden`, !appState.snowEnabled);
      if (btn) {
        btn.classList.toggle(`is-active`, appState.snowEnabled);
        btn.setAttribute(`aria-pressed`, String(appState.snowEnabled));
        const span = btn.querySelector(`span`);
        if (span) span.textContent = appState.snowEnabled ? `Tuyết rơi: Bật` : `Tuyết rơi: Tắt`;
      }
      playClickPop();
      saveState();
    }

    // =========================================================================
    // 5. SPEECH SYNTHESIS HELPER
    // =========================================================================
    function speakText(text, rate) {
      playClickPop();
      if (`speechSynthesis` in window) {
        try {
          window.speechSynthesis.cancel();
          const utter = new SpeechSynthesisUtterance(text);
          utter.lang = `en-US`;
          utter.rate = rate || 0.86;
          utter.pitch = 1.0;
          window.speechSynthesis.speak(utter);
        } catch (err) {
          // Graceful silence if blocked
        }
      }
    }

    // =========================================================================
    // 6. SECTION 1: VOCABULARY & MANDATORY MIC UNLOCK
    // =========================================================================
    function getGlobalWordIndex(stageId, wordIdx) {
      let total = 0;
      for (let i = 0; i < stageId; i++) {
        total += VOCAB_STAGES[i].words.length;
      }
      return total + wordIdx;
    }

    function getCurrentWordObj() {
      const stage = VOCAB_STAGES[appState.activeStage] || VOCAB_STAGES[0];
      return stage.words[appState.activeWordIdx] || stage.words[0];
    }

    function speakCurrentVocab() {
      const item = getCurrentWordObj();
      speakText(item.word, 0.78);
    }

    function speakCurrentExample() {
      const item = getCurrentWordObj();
      speakText(item.exEn, 0.86);
    }

    function isWordCompleted(stageId, wordIdx) {
      return appState.completedVocabIds.indexOf(`${stageId}-${wordIdx}`) !== -1;
    }

    function isWordUnlocked(stageId, wordIdx) {
      const globalIdx = getGlobalWordIndex(stageId, wordIdx);
      return globalIdx < appState.unlockedVocabCount;
    }

    function renderVocabStudio() {
      const stageTabsEl = document.getElementById(`vocab-stage-tabs`);
      const wordTrackEl = document.getElementById(`vocab-word-track`);
      const stageStatusEl = document.getElementById(`vocab-stage-status`);

      if (stageTabsEl) {
        stageTabsEl.innerHTML = VOCAB_STAGES.map(function(st) {
          const firstIdx = getGlobalWordIndex(st.id, 0);
          const unlocked = firstIdx < appState.unlockedVocabCount;
          const doneCount = st.words.filter(function(_, wi) { return isWordCompleted(st.id, wi); }).length;
          const activeClass = st.id === appState.activeStage ? `is-active` : ``;
          const lockIcon = unlocked ? (doneCount === st.words.length ? `check-circle-2` : `gift`) : `lock`;
          return `
            <button type="button" class="stage-btn ${activeClass}" onclick="selectVocabStage(${st.id})" ${unlocked ? `` : `disabled`}>
              <div>
                <div style="font-weight:600; font-size:0.9rem; color:var(--on-surface);">${st.title}</div>
                <div style="font-size:0.78rem; color:var(--on-surface-variant);">${st.subtitle} (${doneCount}/${st.words.length})</div>
              </div>
              <i data-lucide="${lockIcon}" width="18" height="18"></i>
            </button>
          `;
        }).join(``);
      }

      const stage = VOCAB_STAGES[appState.activeStage] || VOCAB_STAGES[0];
      if (stageStatusEl) {
        stageStatusEl.textContent = `Hộp quà ${stage.id + 1} / ${VOCAB_STAGES.length}`;
      }

      if (wordTrackEl) {
        wordTrackEl.innerHTML = stage.words.map(function(w, idx) {
          const unlocked = isWordUnlocked(stage.id, idx);
          const completed = isWordCompleted(stage.id, idx);
          const isCurrent = idx === appState.activeWordIdx;
          const cls = isCurrent ? `is-current` : (completed ? `is-unlocked` : ``);
          const icon = completed ? `check` : (unlocked ? `mic` : `lock`);
          return `
            <button type="button" class="word-node ${cls}" onclick="selectVocabWord(${idx})" ${unlocked ? `` : `disabled`}>
              <i data-lucide="${icon}" width="13" height="13"></i>
              <span>${idx + 1}. ${w.word}</span>
            </button>
          `;
        }).join(``);
      }

      const item = getCurrentWordObj();
      const completed = isWordCompleted(stage.id, appState.activeWordIdx);
      const setEl = function(id, text) {
        const el = document.getElementById(id);
        if (el) el.textContent = text;
      };
      setEl(`card-pos-badge`, item.pos);
      setEl(`card-word`, item.word);
      setEl(`card-ipa`, item.ipa);
      setEl(`card-meaning`, item.meaning);
      setEl(`card-example-en`, item.exEn);
      setEl(`card-example-vi`, item.exVi);
      setEl(`card-pron-tip`, `Mẹo đọc: ${item.tip}`);
      setEl(`mic-target-word`, item.word);

      const lockBadge = document.getElementById(`card-lock-badge`);
      if (lockBadge) {
        lockBadge.textContent = completed ? `Đã đọc đạt & Mở khóa` : `Chưa mở khóa từ tiếp theo`;
        lockBadge.className = completed ? `badge badge-mint` : `badge badge-brass`;
      }

      const nextBtn = document.getElementById(`btn-vocab-next`);
      if (nextBtn) {
        const isLastOverall = stage.id === VOCAB_STAGES.length - 1 && appState.activeWordIdx === stage.words.length - 1;
        nextBtn.disabled = !completed || isLastOverall;
        const span = nextBtn.querySelector(`span`);
        if (span) {
          span.textContent = isLastOverall ? `Đã hoàn thành toàn bộ` : `Qua từ tiếp theo`;
        }
      }

      const wave = document.getElementById(`mic-wave`);
      if (wave) {
        wave.classList.remove(`is-listening`);
        wave.classList.toggle(`is-passed`, completed);
      }

      const playbackRow = document.getElementById(`mic-playback-row`);
      if (playbackRow) playbackRow.style.display = `none`;

      const feedback = document.getElementById(`mic-feedback`);
      if (feedback) {
        if (completed) {
          feedback.className = `mic-feedback is-success`;
          feedback.innerHTML = `<i data-lucide="check-circle-2" width="16" height="16"></i><span>Tuyệt vời! Em đã hoàn thành phát âm từ <strong>${item.word}</strong>. Em có thể qua từ tiếp theo hoặc luyện lại.</span>`;
        } else {
          feedback.className = `mic-feedback`;
          feedback.innerHTML = `<i data-lucide="info" width="16" height="16"></i><span>Nhấn “Bấm Micro để đọc” và phát âm to, rõ ràng từ <strong>${item.word}</strong> để mở khóa.</span>`;
        }
      }

      if (window.lucide) lucide.createIcons();
    }

    function selectVocabStage(stageId) {
      const firstIdx = getGlobalWordIndex(stageId, 0);
      if (firstIdx >= appState.unlockedVocabCount) return;
      appState.activeStage = stageId;
      // Pick first incomplete word in that stage, or 0
      const stage = VOCAB_STAGES[stageId];
      let targetIdx = 0;
      for (let i = 0; i < stage.words.length; i++) {
        if (!isWordCompleted(stageId, i)) {
          targetIdx = i;
          break;
        }
      }
      appState.activeWordIdx = targetIdx;
      playClickPop();
      renderVocabStudio();
      saveState();
    }

    function selectVocabWord(wordIdx) {
      if (!isWordUnlocked(appState.activeStage, wordIdx)) return;
      appState.activeWordIdx = wordIdx;
      playClickPop();
      renderVocabStudio();
      saveState();
    }

    function goToNextVocab() {
      const stage = VOCAB_STAGES[appState.activeStage];
      if (!isWordCompleted(stage.id, appState.activeWordIdx)) return;
      if (appState.activeWordIdx + 1 < stage.words.length) {
        appState.activeWordIdx += 1;
      } else if (appState.activeStage + 1 < VOCAB_STAGES.length) {
        appState.activeStage += 1;
        appState.activeWordIdx = 0;
      }
      playClickPop();
      renderVocabStudio();
      saveState();
    }

    // String similarity for forgiving 9th-grade Speech Recognition
    function levenshtein(a, b) {
      const m = a.length;
      const n = b.length;
      const dp = [];
      for (let i = 0; i <= m; i++) {
        dp[i] = [i];
      }
      for (let j = 0; j <= n; j++) {
        dp[0][j] = j;
      }
      for (let i = 1; i <= m; i++) {
        for (let j = 1; j <= n; j++) {
          const cost = a[i - 1] === b[j - 1] ? 0 : 1;
          dp[i][j] = Math.min(dp[i - 1][j] + 1, dp[i][j - 1] + 1, dp[i - 1][j - 1] + cost);
        }
      }
      return dp[m][n];
    }

    function matchesTargetSpeech(transcript, wordObj) {
      const clean = transcript.toLowerCase().replace(/[^a-z\s]/g, ` `).trim();
      if (!clean) return false;
      const tokens = clean.split(/\s+/);
      const targets = [wordObj.word.toLowerCase()].concat(wordObj.alts || []);
      for (let t = 0; t < targets.length; t++) {
        const tgt = targets[t].toLowerCase();
        if (clean.indexOf(tgt) !== -1) return true;
        for (let k = 0; k < tokens.length; k++) {
          const dist = levenshtein(tokens[k], tgt);
          const ratio = 1 - dist / Math.max(tokens[k].length, tgt.length);
          if (ratio >= 0.62) return true;
        }
      }
      return false;
    }

    function animateMicBars(active) {
      const wave = document.getElementById(`mic-wave`);
      if (micWaveInterval) {
        clearInterval(micWaveInterval);
        micWaveInterval = null;
      }
      if (!wave) return;
      const bars = wave.querySelectorAll(`.mic-bar`);
      if (!active) {
        wave.classList.remove(`is-listening`);
        bars.forEach(function(bar) { bar.style.height = `10px`; });
        return;
      }
      wave.classList.add(`is-listening`);
      micWaveInterval = setInterval(function() {
        bars.forEach(function(bar) {
          const h = Math.floor(Math.random() * 28) + 8;
          bar.style.height = `${h}px`;
        });
      }, 100);
    }

    function completeCurrentVocabUnlock(msgHtml) {
      const stageId = appState.activeStage;
      const wordIdx = appState.activeWordIdx;
      const key = `${stageId}-${wordIdx}`;
      if (appState.completedVocabIds.indexOf(key) === -1) {
        appState.completedVocabIds.push(key);
      }
      const nextGlobal = getGlobalWordIndex(stageId, wordIdx) + 2;
      if (nextGlobal > appState.unlockedVocabCount) {
        appState.unlockedVocabCount = Math.min(18, nextGlobal);
      }
      animateMicBars(false);
      isListening = false;
      const micBtn = document.getElementById(`btn-mic-record`);
      if (micBtn) {
        micBtn.disabled = false;
        micBtn.innerHTML = `<i data-lucide="mic" width="17" height="17"></i><span>Đọc lại nếu muốn</span>`;
      }
      playSuccessChime();
      renderVocabStudio();
      updateAllProgress();
      saveState();

      const feedback = document.getElementById(`mic-feedback`);
      if (feedback && msgHtml) {
        feedback.className = `mic-feedback is-success`;
        feedback.innerHTML = `<i data-lucide="check-circle-2" width="16" height="16"></i><span>${msgHtml}</span>`;
        if (window.lucide) lucide.createIcons();
      }
    }

    function startMicCheck() {
      if (isListening) return;
      const item = getCurrentWordObj();
      const feedback = document.getElementById(`mic-feedback`);
      const micBtn = document.getElementById(`btn-mic-record`);
      const playbackRow = document.getElementById(`mic-playback-row`);
      if (playbackRow) playbackRow.style.display = `none`;

      const Recognition = window.SpeechRecognition || window.webkitSpeechRecognition;

      // Use real SpeechRecognition if available and hasn't repeatedly failed due to sandbox perms
      if (Recognition && speechRecFailedCount < 1) {
        try {
          const rec = new Recognition();
          activeRecognition = rec;
          rec.lang = `en-US`;
          rec.interimResults = false;
          rec.maxAlternatives = 3;

          isListening = true;
          animateMicBars(true);
          if (micBtn) {
            micBtn.disabled = true;
            micBtn.innerHTML = `<i data-lucide="radio" width="17" height="17"></i><span>Đang nghe… Hãy đọc to</span>`;
          }
          if (feedback) {
            feedback.className = `mic-feedback`;
            feedback.innerHTML = `<i data-lucide="mic" width="16" height="16"></i><span>Micro đang bật! Hãy đọc to, rõ từ <strong>${item.word}</strong>.</span>`;
          }
          if (window.lucide) lucide.createIcons();

          let resolved = false;
          rec.onresult = function(event) {
            resolved = true;
            const results = event.results[0];
            let matched = false;
            let heardList = [];
            for (let i = 0; i < results.length; i++) {
              const t = results[i].transcript;
              heardList.push(t);
              if (matchesTargetSpeech(t, item)) {
                matched = true;
                break;
              }
            }
            isListening = false;
            animateMicBars(false);
            if (micBtn) {
              micBtn.disabled = false;
              micBtn.innerHTML = `<i data-lucide="mic" width="17" height="17"></i><span>Bấm Micro để đọc</span>`;
            }
            if (matched) {
              completeCurrentVocabUnlock(`Chuẩn xác! Máy nhận diện em đọc từ <strong>${item.word}</strong> (“${heardList[0]}”). Đã mở khóa từ tiếp theo!`);
            } else {
              playGentleError();
              if (feedback) {
                feedback.className = `mic-feedback is-warn`;
                feedback.innerHTML = `<i data-lucide="alert-circle" width="16" height="16"></i><span>Máy nghe được “${heardList[0] || `…`}” — chưa khớp với <strong>${item.word}</strong>. Em bấm “Nghe mẫu chậm” rồi thử đọc lại nhé!</span>`;
              }
              if (window.lucide) lucide.createIcons();
            }
          };

          rec.onerror = function(err) {
            resolved = true;
            isListening = false;
            animateMicBars(false);
            if (err.error === `not-allowed` || err.error === `service-not-allowed` || err.error === `network` || err.error === `audio-capture`) {
              speechRecFailedCount += 1;
              startMediaOrEchoFallback();
            } else {
              if (micBtn) {
                micBtn.disabled = false;
                micBtn.innerHTML = `<i data-lucide="mic" width="17" height="17"></i><span>Bấm Micro để đọc</span>`;
              }
              if (feedback) {
                feedback.className = `mic-feedback is-warn`;
                feedback.innerHTML = `<i data-lucide="alert-circle" width="16" height="16"></i><span>Chưa nghe rõ giọng nói (${err.error}). Em bấm lại Micro và đọc sát vào mic hơn nhé!</span>`;
              }
              if (window.lucide) lucide.createIcons();
            }
          };

          rec.onend = function() {
            if (!resolved && isListening) {
              isListening = false;
              animateMicBars(false);
              if (micBtn) {
                micBtn.disabled = false;
                micBtn.innerHTML = `<i data-lucide="mic" width="17" height="17"></i><span>Bấm Micro để đọc</span>`;
              }
            }
          };

          rec.start();
          return;
        } catch (e) {
          speechRecFailedCount += 1;
        }
      }

      // Fallback: MediaRecorder or Guided Echo 2-second speaking check
      startMediaOrEchoFallback();
    }

    function startMediaOrEchoFallback() {
      const item = getCurrentWordObj();
      const feedback = document.getElementById(`mic-feedback`);
      const micBtn = document.getElementById(`btn-mic-record`);
      const playbackRow = document.getElementById(`mic-playback-row`);
      const playBtn = document.getElementById(`btn-play-recording`);

      if (navigator.mediaDevices && typeof navigator.mediaDevices.getUserMedia === `function` && window.MediaRecorder) {
        navigator.mediaDevices.getUserMedia({ audio: true }).then(function(stream) {
          isListening = true;
          animateMicBars(true);
          recordedChunks = [];
          mediaRecorder = new MediaRecorder(stream);
          mediaRecorder.ondataavailable = function(e) {
            if (e.data && e.data.size > 0) recordedChunks.push(e.data);
          };
          mediaRecorder.onstop = function() {
            stream.getTracks().forEach(function(tr) { tr.stop(); });
            isListening = false;
            animateMicBars(false);
            if (recordedChunks.length > 0) {
              const blob = new Blob(recordedChunks, { type: `audio/webm` });
              if (lastRecordingUrl) URL.revokeObjectURL(lastRecordingUrl);
              lastRecordingUrl = URL.createObjectURL(blob);
            }
            if (micBtn) {
              micBtn.disabled = false;
              micBtn.innerHTML = `<i data-lucide="mic" width="17" height="17"></i><span>Ghi âm lại</span>`;
            }
            if (playbackRow) playbackRow.style.display = `flex`;
            if (playBtn) playBtn.style.display = lastRecordingUrl ? `inline-flex` : `none`;
            if (feedback) {
              feedback.className = `mic-feedback is-warn`;
              feedback.innerHTML = `<i data-lucide="headphones" width="16" height="16"></i><span>Đã ghi xong! Em hãy bấm <strong>Nghe lại giọng của em</strong> so sánh với mẫu rồi bấm <strong>Xác nhận đã đọc chuẩn</strong> để mở khóa.</span>`;
            }
            if (window.lucide) lucide.createIcons();
          };

          if (micBtn) {
            micBtn.disabled = true;
            micBtn.innerHTML = `<i data-lucide="radio" width="17" height="17"></i><span>Đang ghi âm (2.2 giây)…</span>`;
          }
          if (feedback) {
            feedback.className = `mic-feedback`;
            feedback.innerHTML = `<i data-lucide="mic" width="16" height="16"></i><span>Đang ghi âm giọng em! Hãy đọc to từ <strong>${item.word}</strong> (${item.ipa}).</span>`;
          }
          if (window.lucide) lucide.createIcons();
          mediaRecorder.start();
          setTimeout(function() {
            if (mediaRecorder && mediaRecorder.state === `recording`) {
              mediaRecorder.stop();
            }
          }, 2200);
        }).catch(function() {
          runGuidedEchoCheck();
        });
      } else {
        runGuidedEchoCheck();
      }
    }

    function runGuidedEchoCheck() {
      const item = getCurrentWordObj();
      const feedback = document.getElementById(`mic-feedback`);
      const micBtn = document.getElementById(`btn-mic-record`);
      const playbackRow = document.getElementById(`mic-playback-row`);
      const playBtn = document.getElementById(`btn-play-recording`);

      isListening = true;
      animateMicBars(true);
      if (micBtn) {
        micBtn.disabled = true;
        micBtn.innerHTML = `<i data-lucide="radio" width="17" height="17"></i><span>Hãy đọc to theo nhịp (2 giây)…</span>`;
      }
      if (feedback) {
        feedback.className = `mic-feedback`;
        feedback.innerHTML = `<i data-lucide="volume-2" width="16" height="16"></i><span>Chế độ Luyện đọc theo nhịp: Hãy đọc to rõ từ <strong>${item.word}</strong> (${item.ipa}) trong khi thanh sóng đang chạy!</span>`;
      }
      if (window.lucide) lucide.createIcons();

      setTimeout(function() {
        isListening = false;
        animateMicBars(false);
        if (micBtn) {
          micBtn.disabled = false;
          micBtn.innerHTML = `<i data-lucide="mic" width="17" height="17"></i><span>Đọc lại</span>`;
        }
        if (playbackRow) playbackRow.style.display = `flex`;
        if (playBtn) playBtn.style.display = `none`;
        if (feedback) {
          feedback.className = `mic-feedback is-warn`;
          feedback.innerHTML = `<i data-lucide="check" width="16" height="16"></i><span>Trình duyệt trong khung nhúng chưa cấp quyền micro trực tiếp. Em hãy tự kiểm tra lại âm ${item.ipa} rồi bấm <strong>Xác nhận đã đọc chuẩn</strong> để mở khóa!</span>`;
        }
        if (window.lucide) lucide.createIcons();
      }, 1800);
    }

    function playLastRecording() {
      if (!lastRecordingUrl) return;
      const audio = new Audio(lastRecordingUrl);
      audio.play().catch(function() {});
    }

    function confirmFallbackUnlock() {
      const item = getCurrentWordObj();
      completeCurrentVocabUnlock(`Đã xác nhận phát âm từ <strong>${item.word}</strong>! Từ tiếp theo đã được mở khóa.`);
    }

    function renderVocabReferenceTable() {
      const container = document.getElementById(`vocab-ref-container`);
      if (!container) return;
      const filtered = FULL_VOCAB_LIST.filter(function(row) {
        if (currentVocabFilter === `all`) return true;
        if (currentVocabFilter === `wf`) return row.wf !== `—`;
        return row.pos === currentVocabFilter;
      });
      const rowsHtml = filtered.map(function(row) {
        return `
          <tr>
            <td>
              <button type="button" class="sound-chip" onclick="speakText('${row.word}')">
                <i data-lucide="volume-2" width="13" height="13"></i>
                <strong>${row.word}</strong>
              </button>
            </td>
            <td style="font-family:var(--font-label); font-size:0.8125rem; color:var(--tertiary);">${row.posLabel}<br>${row.ipa}</td>
            <td>${row.meaning}</td>
            <td style="font-size:0.8125rem; color:var(--on-surface-variant);">${row.wf}</td>
          </tr>
        `;
      }).join(``);
      container.innerHTML = `
        <table>
          <thead>
            <tr>
              <th>Từ vựng (Bấm để nghe)</th>
              <th>Loại &amp; Phiên âm</th>
              <th>Nghĩa tiếng Việt</th>
              <th>Gia đình từ (Word Formation)</th>
            </tr>
          </thead>
          <tbody>${rowsHtml}</tbody>
        </table>
      `;
      if (window.lucide) lucide.createIcons();
    }

    function filterVocabTable(filterType, btn) {
      currentVocabFilter = filterType;
      const buttons = document.querySelectorAll(`[data-vfilter]`);
      buttons.forEach(function(b) { b.classList.remove(`is-active`); });
      if (btn) btn.classList.add(`is-active`);
      playClickPop();
      renderVocabReferenceTable();
    }

    // =========================================================================
    // 7. SECTION 2: GRAMMAR TRANSFORMER & MINI QUIZ
    // =========================================================================
    function renderGrammarSection() {
      const pickerEl = document.getElementById(`grammar-example-picker`);
      if (pickerEl) {
        pickerEl.innerHTML = GRAMMAR_EXAMPLES.map(function(ex, idx) {
          const active = idx === appState.grammarExampleIdx ? `is-active` : ``;
          return `<button type="button" class="btn btn-sm btn-toggle ${active}" onclick="selectGrammarExample(${idx})">${ex.label}</button>`;
        }).join(``);
      }

      const ex = GRAMMAR_EXAMPLES[appState.grammarExampleIdx] || GRAMMAR_EXAMPLES[0];
      const stepObj = ex.steps[appState.grammarStep] || ex.steps[0];
      const badgeEl = document.getElementById(`step-badge`);
      const sentEl = document.getElementById(`transformer-sentence`);
      const expEl = document.getElementById(`transformer-explain`);
      if (badgeEl) badgeEl.textContent = stepObj.badge;
      if (sentEl) sentEl.innerHTML = stepObj.html;
      if (expEl) expEl.textContent = stepObj.explain;

      const stepBtns = document.querySelectorAll(`[data-gstep]`);
      stepBtns.forEach(function(btn) {
        btn.classList.toggle(`is-active`, Number(btn.getAttribute(`data-gstep`)) === appState.grammarStep);
      });

      renderMiniQuiz();
    }

    function selectGrammarExample(idx) {
      appState.grammarExampleIdx = idx;
      appState.grammarStep = 0;
      playClickPop();
      renderGrammarSection();
      saveState();
    }

    function setGrammarStep(step) {
      appState.grammarStep = step;
      playClickPop();
      renderGrammarSection();
      saveState();
    }

    function speakGrammarStep() {
      const ex = GRAMMAR_EXAMPLES[appState.grammarExampleIdx] || GRAMMAR_EXAMPLES[0];
      speakText(ex.speech, 0.85);
    }

    function renderMiniQuiz() {
      const container = document.getElementById(`mini-quiz-container`);
      if (!container) return;
      container.innerHTML = MINI_QUIZ.map(function(item) {
        const solved = appState.miniQuizSolved.indexOf(item.id) !== -1;
        const optsHtml = item.options.map(function(opt, oIdx) {
          const cls = solved && opt.ok ? `is-right` : ``;
          return `<button type="button" class="btn btn-sm mini-opt ${cls}" onclick="answerMiniQuiz(${item.id}, ${oIdx}, this)">${opt.text}</button>`;
        }).join(``);
        const solvedMsg = solved ? item.options.find(function(o) { return o.ok; }).msg : `Hãy chọn 1 đáp án đúng nhất.`;
        const msgColor = solved ? `var(--positive)` : `var(--on-surface-variant)`;
        return `
          <div class="observation-well" style="display:grid; gap: var(--space-sm);">
            <div style="font-weight:600; font-size:0.9375rem;">${item.q}</div>
            <div style="display:grid; gap: var(--space-xs);">${optsHtml}</div>
            <div id="mini-msg-${item.id}" style="font-size:0.8125rem; color:${msgColor};">${solvedMsg}</div>
          </div>
        `;
      }).join(``);
    }

    function answerMiniQuiz(qId, optIdx, btnEl) {
      const q = MINI_QUIZ.find(function(x) { return x.id === qId; });
      if (!q) return;
      const opt = q.options[optIdx];
      const msgEl = document.getElementById(`mini-msg-${qId}`);
      if (opt.ok) {
        if (appState.miniQuizSolved.indexOf(qId) === -1) {
          appState.miniQuizSolved.push(qId);
        }
        playSuccessChime();
        renderMiniQuiz();
        updateAllProgress();
        saveState();
      } else {
        playGentleError();
        if (btnEl) btnEl.classList.add(`is-wrong`);
        if (msgEl) {
          msgEl.style.color = `var(--error)`;
          msgEl.textContent = opt.msg;
        }
      }
    }

    // =========================================================================
    // 8. SECTION 3: TYPE-UNTIL-CORRECT PRACTICE ARENA
    // =========================================================================
    function getActiveExerciseList() {
      return appState.practiceMode === `fill` ? FILL_EXERCISES : REWRITE_EXERCISES;
    }

    function getActiveSolvedList() {
      return appState.practiceMode === `fill` ? appState.fillSolvedIds : appState.rewriteSolvedIds;
    }

    function getActiveIndex() {
      return appState.practiceMode === `fill` ? appState.fillCurrentIdx : appState.rewriteCurrentIdx;
    }

    function setActiveIndex(idx) {
      if (appState.practiceMode === `fill`) appState.fillCurrentIdx = idx;
      else appState.rewriteCurrentIdx = idx;
    }

    function switchPracticeMode(mode) {
      appState.practiceMode = mode;
      playClickPop();
      renderPracticeArena();
      saveState();
    }

    function renderPracticeArena() {
      const tabA = document.getElementById(`tab-part-3a`);
      const tabB = document.getElementById(`tab-part-3b`);
      if (tabA) tabA.classList.toggle(`is-active`, appState.practiceMode === `fill`);
      if (tabB) tabB.classList.toggle(`is-active`, appState.practiceMode === `rewrite`);

      const c3a = document.getElementById(`count-3a`);
      const c3b = document.getElementById(`count-3b`);
      if (c3a) c3a.textContent = String(appState.fillSolvedIds.length);
      if (c3b) c3b.textContent = String(appState.rewriteSolvedIds.length);

      const list = getActiveExerciseList();
      const solved = getActiveSolvedList();
      const curIdx = getActiveIndex();
      const item = list[curIdx] || list[0];
      const isSolved = solved.indexOf(item.id) !== -1;

      const railEl = document.getElementById(`practice-rail`);
      if (railEl) {
        railEl.innerHTML = list.map(function(q, i) {
          const done = solved.indexOf(q.id) !== -1;
          const unlocked = i <= solved.length;
          const active = i === curIdx;
          const cls = active ? `is-active` : (done ? `is-done` : ``);
          const icon = done ? `check` : (unlocked ? `circle-dot` : `lock`);
          return `
            <button type="button" class="q-pill ${cls}" onclick="selectPracticeQuestion(${i})" ${unlocked ? `` : `disabled`}>
              <i data-lucide="${icon}" width="13" height="13"></i>
              <span>${i + 1}</span>
            </button>
          `;
        }).join(``);
      }

      const curBadge = document.getElementById(`practice-current-badge`);
      if (curBadge) curBadge.textContent = `Câu ${curIdx + 1} / ${list.length}`;

      const typeLabel = document.getElementById(`practice-type-label`);
      if (typeLabel) {
        typeLabel.textContent = appState.practiceMode === `fill`
          ? `3A. Gõ từ vựng / Chia dạng từ Unit 7`
          : `3B. Viết lại câu hỏi Yes/No sang Câu tường thuật`;
      }

      const promptText = document.getElementById(`practice-prompt-text`);
      if (promptText) promptText.textContent = item.prompt;

      const starterBox = document.getElementById(`practice-starter-box`);
      if (starterBox) {
        if (item.starter) {
          starterBox.style.display = `block`;
          starterBox.textContent = `Phần mở đầu cho sẵn: “${item.starter} …” (Em chỉ cần gõ tiếp phần còn lại)`;
        } else {
          starterBox.style.display = `none`;
        }
      }

      const subhint = document.getElementById(`practice-subhint`);
      if (subhint) subhint.textContent = item.subhint;

      const inputLabel = document.getElementById(`practice-input-label`);
      if (inputLabel) {
        inputLabel.textContent = appState.practiceMode === `fill`
          ? `Gõ 1 từ tiếng Anh chính xác vào ô trống:`
          : (item.starter ? `Gõ tiếp phần còn lại sau chữ “${item.starter}”:` : `Gõ lại cả câu tường thuật hoàn chỉnh:`);
      }

      const inputEl = document.getElementById(`practice-input`);
      if (inputEl) {
        inputEl.value = isSolved ? (item.sampleAnswer || item.answer) : ``;
        inputEl.classList.remove(`is-wrong`, `is-correct`);
        if (isSolved) inputEl.classList.add(`is-correct`);
      }

      const nextBtn = document.getElementById(`btn-next-question`);
      if (nextBtn) {
        const isLast = curIdx === list.length - 1;
        nextBtn.disabled = !isSolved || isLast;
        const span = nextBtn.querySelector(`span`);
        if (span) span.textContent = isLast ? `Đã hết phần này` : `Qua câu tiếp theo`;
      }

      const fb = document.getElementById(`practice-feedback`);
      if (fb) {
        if (isSolved) {
          fb.className = `diagnostic-box is-success`;
          fb.innerHTML = `<div style="display:flex; align-items:center; gap:var(--space-sm); color:var(--positive); font-weight:600;">
            <i data-lucide="check-circle-2" width="17" height="17"></i>
            <span>Chính xác! Đáp án chuẩn: “${item.sampleAnswer || item.answer}”. Em đã mở khóa câu tiếp theo.</span>
          </div>`;
        } else {
          fb.className = `diagnostic-box`;
          fb.innerHTML = `<div style="display:flex; align-items:center; gap:var(--space-sm); color:var(--on-surface-variant); font-size:0.9rem;">
            <i data-lucide="lightbulb" width="17" height="17"></i>
            <span>Gõ đáp án rồi bấm <strong>Kiểm tra đáp án</strong>. Hệ thống sẽ khóa câu kế tiếp cho đến khi em gõ đúng.</span>
          </div>`;
        }
      }

      if (window.lucide) lucide.createIcons();
    }

    function selectPracticeQuestion(idx) {
      const solved = getActiveSolvedList();
      if (idx > solved.length) return;
      setActiveIndex(idx);
      playClickPop();
      renderPracticeArena();
      saveState();
    }

    function speakPracticePrompt() {
      const list = getActiveExerciseList();
      const item = list[getActiveIndex()] || list[0];
      const cleanPrompt = item.prompt.replace(/_+/g, `blank`).replace(/\(.*?\)/g, ``);
      speakText(cleanPrompt, 0.85);
    }

    function handlePracticeKeydown(event) {
      if (event.key === `Enter`) {
        event.preventDefault();
        checkPracticeAnswer();
      }
    }

    function normalizeAnswerText(raw) {
      return raw
        .trim()
        .toLowerCase()
        .replace(/[“”"']/g, ``)
        .replace(/\s+/g, ` `)
        .replace(/\.+$/, ``)
        .trim();
    }

    function diagnoseMistake(rawInput, item, attempts) {
      const tips = [];
      const trimmed = rawInput.trim();
      const lower = trimmed.toLowerCase();

      if (appState.practiceMode === `fill`) {
        if (item.rootWord && lower === item.rootWord.toLowerCase()) {
          tips.push(`Em mới gõ lại từ gốc “${item.rootWord}” trong ngoặc! Hãy biến đổi nó sang đúng từ loại cần điền nhé.`);
        } else {
          const dist = levenshtein(lower, item.answer.toLowerCase());
          if (dist <= 2) {
            tips.push(`Gần đúng rồi! Em chỉ sai nhẹ ${dist} chữ cái trong từ tiếng Anh. Hãy kiểm tra lại chính tả.`);
          } else {
            tips.push(`Từ vừa gõ chưa khớp với đáp án của câu này.`);
          }
        }
      } else {
        // Detailed Vietnamese Reported Speech Diagnostics
        if (trimmed.indexOf(`?`) !== -1) {
          tips.push(`Lỗi dấu câu: Câu gián tiếp là câu tường thuật, KHÔNG dùng dấu chấm hỏi (?) ở cuối — hãy thay bằng dấu chấm (.).`);
        }
        if (item.requireIfWhether && !(/\bif\b|\bwhether\b/i.test(lower))) {
          tips.push(`Thiếu liên từ Bước 1: Câu hỏi Yes/No bắt buộc phải có từ nối “if” hoặc “whether” ngay sau người được hỏi.`);
        }
        if (/\b(do|does|did)\b/i.test(lower)) {
          tips.push(`Lỗi trợ động từ: Trong câu gián tiếp KHÔNG giữ lại “do / does / did”. Hãy xóa từ này đi và lùi thì cho động từ chính.`);
        }
        if (/\b(will|can|may)\b/i.test(lower) && item.sampleAnswer.toLowerCase().match(/\b(would|could|might)\b/)) {
          tips.push(`Lỗi Bước 2 (Lùi thì): Em chưa lùi động từ khuyết thiếu! Nhớ đổi: will → would, can → could.`);
        }
        if (/\b(is|are|have|has|enjoy|watch|finish)\b/i.test(lower)) {
          tips.push(`Lỗi Bước 2 (Lùi thì): Động từ vẫn đang ở hiện tại/nguyên mẫu — hãy lùi một thì về quá khứ (was/were, had + V3/ed, V2/ed).`);
        }
        if (/\b(yesterday|tomorrow|tonight|last night|here|this)\b/i.test(lower)) {
          tips.push(`Lỗi Bước 3 (Thời gian/Nơi chốn): Em vẫn giữ từ cũ (${lower.match(/\b(yesterday|tomorrow|tonight|last night|here|this)\b/i)[0]}). Hãy đổi theo bảng (yesterday → the day before, tomorrow → the next day, tonight → that night, last night → the night before, here → there, this → that).`);
        }
        if (/\b(you|your)\b/i.test(lower)) {
          tips.push(`Lỗi Bước 1 (Đổi ngôi): Đại từ “you / your” cần đổi theo người được hỏi (I/my, she/her, they/their, we/our).`);
        }
        if (tips.length === 0) {
          tips.push(`Câu của em gần đúng cấu trúc nhưng vẫn còn sai lệch một từ hoặc trật tự từ. Hãy đối chiếu với 3 gợi ý từng bước bên dưới nhé!`);
        }
      }

      // Progressive step-by-step hints from item.hints
      const hintCount = Math.min(attempts, item.hints.length);
      const stepCards = item.hints.slice(0, hintCount).map(function(h) {
        return `<div class="hint-step-card">${h}</div>`;
      }).join(``);

      return { tips: tips, stepCards: stepCards };
    }

    function checkPracticeAnswer() {
      const list = getActiveExerciseList();
      const solved = getActiveSolvedList();
      const curIdx = getActiveIndex();
      const item = list[curIdx];
      const inputEl = document.getElementById(`practice-input`);
      const fb = document.getElementById(`practice-feedback`);
      if (!inputEl || !fb || !item) return;

      const raw = inputEl.value;
      if (!raw.trim()) {
        playGentleError();
        inputEl.classList.add(`is-wrong`);
        fb.className = `diagnostic-box is-error`;
        fb.innerHTML = `<div style="color:var(--error); font-weight:600;">Ô trống đang rỗng! Em hãy gõ đáp án tiếng Anh vào trước khi bấm kiểm tra nhé.</div>`;
        return;
      }

      const hasQuestionMark = raw.indexOf(`?`) !== -1;
      const normalized = normalizeAnswerText(raw);
      const isMatch = !hasQuestionMark && item.accepted.indexOf(normalized) !== -1;

      if (isMatch) {
        if (solved.indexOf(item.id) === -1) {
          solved.push(item.id);
        }
        inputEl.classList.remove(`is-wrong`);
        inputEl.classList.add(`is-correct`);
        playSuccessChime();
        renderPracticeArena();
        updateAllProgress();
        saveState();
      } else {
        wrongAttemptsMap[item.id] = (wrongAttemptsMap[item.id] || 0) + 1;
        const attempts = wrongAttemptsMap[item.id];
        inputEl.classList.remove(`is-correct`);
        inputEl.classList.add(`is-wrong`);
        playGentleError();

        const diag = diagnoseMistake(raw, item, attempts);
        const tipsHtml = diag.tips.map(function(t) {
          return `<div style="font-size:0.9rem; color:var(--on-surface);">• ${t}</div>`;
        }).join(``);

        fb.className = `diagnostic-box is-error`;
        fb.innerHTML = `
          <div style="display:flex; align-items:center; justify-content:space-between; gap:var(--space-sm);">
            <span style="color:var(--error); font-weight:600; display:inline-flex; align-items:center; gap:6px;">
              <i data-lucide="alert-triangle" width="16" height="16"></i>
              Chưa chính xác (Lần thử ${attempts}) — Hãy sửa lại để mở khóa câu tiếp theo:
            </span>
          </div>
          ${tipsHtml}
          <div class="hint-steps">
            <div class="section-kicker" style="margin:4px 0 0 0; color:var(--tertiary);">Gợi ý từng bước (tự mở dần sau mỗi lần thử):</div>
            ${diag.stepCards}
          </div>
        `;
        if (window.lucide) lucide.createIcons();
      }
    }

    function goToNextPractice() {
      const list = getActiveExerciseList();
      const solved = getActiveSolvedList();
      const curIdx = getActiveIndex();
      const item = list[curIdx];
      if (!item || solved.indexOf(item.id) === -1) return;
      if (curIdx + 1 < list.length) {
        setActiveIndex(curIdx + 1);
        playClickPop();
        renderPracticeArena();
        saveState();
      }
    }

    // =========================================================================
    // 9. PROGRESS & CHRISTMAS TREE ORNAMENTS + REPORT EXPORT
    // =========================================================================
    function updateAllProgress() {
      const vocabDone = appState.completedVocabIds.length;
      const grammarDone = appState.miniQuizSolved.length;
      const practiceDone = appState.fillSolvedIds.length + appState.rewriteSolvedIds.length;

      const setText = function(id, txt) {
        const el = document.getElementById(id);
        if (el) el.textContent = txt;
      };
      const setWidth = function(id, pct) {
        const el = document.getElementById(id);
        if (el) el.style.width = `${Math.min(100, Math.round(pct))}%`;
      };

      setText(`prog-vocab-text`, `${vocabDone} / 18 từ`);
      setWidth(`prog-vocab-bar`, (vocabDone / 18) * 100);

      setText(`prog-grammar-text`, `${grammarDone} / 3 câu`);
      setWidth(`prog-grammar-bar`, (grammarDone / 3) * 100);

      setText(`prog-practice-text`, `${practiceDone} / 18 câu`);
      setWidth(`prog-practice-bar`, (practiceDone / 18) * 100);

      // Light up 8 Christmas Tree Ornaments based on milestones
      const milestones = [
        vocabDone >= 3,
        vocabDone >= 6,
        vocabDone >= 12,
        vocabDone >= 18,
        grammarDone >= 3,
        practiceDone >= 5,
        practiceDone >= 11,
        practiceDone >= 18
      ];
      const colors = [
        `var(--primary)`, `var(--tertiary)`, `var(--positive)`, `var(--primary)`,
        `var(--tertiary)`, `var(--data-4)`, `var(--primary)`, `var(--positive)`
      ];
      let litCount = 0;
      for (let i = 0; i < milestones.length; i++) {
        const orn = document.getElementById(`orn-${i + 1}`);
        if (milestones[i]) {
          litCount += 1;
          if (orn) orn.setAttribute(`fill`, colors[i]);
        } else if (orn) {
          orn.setAttribute(`fill`, `var(--outline-variant)`);
        }
      }

      const star = document.getElementById(`tree-star`);
      if (star) {
        star.setAttribute(`fill`, litCount === 8 ? `var(--primary)` : `var(--outline-variant)`);
      }

      setText(`total-stars-badge`, `${litCount} / 8 đèn`);

      const certHeading = document.getElementById(`cert-heading`);
      const certDesc = document.getElementById(`cert-desc`);
      if (litCount === 8) {
        if (certHeading) certHeading.textContent = `Chúc mừng Giáng Sinh! Em đã hoàn thành xuất sắc 100% Bài tập Ms Thảo!`;
        if (certDesc) certDesc.textContent = `Cây thông Giáng Sinh đã sáng rực 8/8 đèn! Em đã mở khóa toàn bộ 18 từ vựng, nắm vững câu gián tiếp Yes/No và vượt qua 18 câu gõ đáp án.`;
      } else {
        if (certHeading) certHeading.textContent = `Hành trình chinh phục Unit 7 đang diễn ra (${litCount}/8 đèn sáng)!`;
        if (certDesc) certDesc.textContent = `Hoàn thành tiếp các từ vựng phát âm và bài tập gõ đáp án để thắp sáng toàn bộ Cây thông Giáng Sinh.`;
      }
    }

    function downloadStudyReport() {
      playClickPop();
      const lines = [
        `PHIEU KET QUA ON TAP - BAI TAP MS THAO`,
        `Mon: Tieng Anh Lop 9 - Unit 7: Natural Wonders of the World`,
        `--------------------------------------------------------`,
        `1. Luyen noi mo khoa Tu vung & Phat am (/sl/, /sn/): ${appState.completedVocabIds.length} / 18 tu`,
        `2. Kiem tra nhanh Ngu phap Cau gian tiep Yes/No: ${appState.miniQuizSolved.length} / 3 cau`,
        `3. Thuc hanh go dap an Dien tu Unit 7 (3A): ${appState.fillSolvedIds.length} / 8 cau`,
        `4. Thuc hanh go dap an Viet lai cau Yes/No (3B): ${appState.rewriteSolvedIds.length} / 10 cau`,
        `--------------------------------------------------------`,
        `Chuc em mot mua Giang Sinh am ap va dat diem cao trong bai kiem tra Unit 7!`
      ].join(`\n`);

      if (window.notebookAppApi && typeof window.notebookAppApi.triggerFileDownload === `function`) {
        window.notebookAppApi.triggerFileDownload({
          content: lines,
          contentType: `text/plain`,
          encoding: `UTF-8`,
          filename: `ket-qua-unit7-ms-thao.txt`
        });
      } else {
        const blob = new Blob([lines], { type: `text/plain;charset=utf-8` });
        const url = URL.createObjectURL(blob);
        const a = document.createElement(`a`);
        a.href = url;
        a.download = `ket-qua-unit7-ms-thao.txt`;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      }
    }

    function handleResetProgress(btn) {
      if (!btn) return;
      if (btn.dataset.armed !== `true`) {
        btn.dataset.armed = `true`;
        const span = btn.querySelector(`span`);
        if (span) span.textContent = `Bấm lại để xác nhận xóa`;
        setTimeout(function() {
          if (btn.dataset.armed === `true`) {
            btn.dataset.armed = `false`;
            if (span) span.textContent = `Đặt lại tiến độ`;
          }
        }, 4000);
        return;
      }
      btn.dataset.armed = `false`;
      const span = btn.querySelector(`span`);
      if (span) span.textContent = `Đặt lại tiến độ`;

      appState = {
        unlockedVocabCount: 1,
        completedVocabIds: [],
        activeStage: 0,
        activeWordIdx: 0,
        grammarStep: 0,
        grammarExampleIdx: 0,
        miniQuizSolved: [],
        practiceMode: `fill`,
        fillCurrentIdx: 0,
        fillSolvedIds: [],
        rewriteCurrentIdx: 0,
        rewriteSolvedIds: [],
        snowEnabled: appState.snowEnabled,
        sfxEnabled: appState.sfxEnabled
      };
      wrongAttemptsMap = {};
      playClickPop();
      renderVocabStudio();
      renderGrammarSection();
      renderPracticeArena();
      updateAllProgress();
      saveState();
    }

    // =========================================================================
    // 10. INITIALIZATION
    // =========================================================================
    async function initApp() {
      await loadState();

      // Update capability badge
      const capBadge = document.getElementById(`mic-capability-badge`);
      if (capBadge) {
        capBadge.textContent = speechRecSupported
          ? `Hỗ trợ nhận diện giọng nói + Thu âm`
          : `Chế độ Thu âm / Luyện đọc theo nhịp`;
      }

      // Apply snow/sfx button states
      const snowCanvas = document.getElementById(`snow-canvas`);
      if (snowCanvas) snowCanvas.classList.toggle(`is-hidden`, !appState.snowEnabled);
      const snowBtn = document.getElementById(`btn-snow`);
      if (snowBtn) {
        snowBtn.classList.toggle(`is-active`, appState.snowEnabled);
        snowBtn.setAttribute(`aria-pressed`, String(appState.snowEnabled));
        const s = snowBtn.querySelector(`span`);
        if (s) s.textContent = appState.snowEnabled ? `Tuyết rơi: Bật` : `Tuyết rơi: Tắt`;
      }
      const sfxBtn = document.getElementById(`btn-sfx`);
      if (sfxBtn) {
        sfxBtn.classList.toggle(`is-active`, appState.sfxEnabled);
        sfxBtn.setAttribute(`aria-pressed`, String(appState.sfxEnabled));
        const s = sfxBtn.querySelector(`span`);
        if (s) s.textContent = appState.sfxEnabled ? `Âm thanh: Bật` : `Âm thanh: Tắt`;
      }

      initSnowCanvas();
      renderVocabStudio();
      renderVocabReferenceTable();
      renderGrammarSection();
      renderPracticeArena();
      updateAllProgress();

      if (window.lucide) lucide.createIcons();
      if (window.notebookAppApi && typeof window.notebookAppApi.notifyAppReady === `function`) {
        window.notebookAppApi.notifyAppReady();
      }
    }

    document.addEventListener(`DOMContentLoaded`, initApp);
  </script>
</body>
</html>
