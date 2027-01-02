# 🧪 Regex Recipes

**A use-case-first regex tool.** Pick what you want to match, get the working pattern and ready-to-use code.

Unlike regex101 which gives you an empty input and expects you to already know regex syntax, Regex Recipes starts from what you're trying to accomplish and provides tested patterns with full documentation.

🔗 **[Live Demo](https://regex-recipes.vercel.app)** 

---

## ✨ Features

### 🎯 **30+ Ready-to-Use Patterns**
Pre-built, tested regex patterns organized by real-world use cases:
- **Validation** - Email, URL, Phone, IP Address, Credit Card, UUID, etc.
- **Extraction** - Numbers, Hashtags, @Mentions, URLs, Prices, File Extensions
- **Formatting** - Dates (ISO, US), Time (24h, 12h AM/PM), ZIP Codes
- **Parsing** - Markdown Links, Headers, Query Strings, CSV, JSON, Log Timestamps
- **Security** - Password Strength, JWT Tokens

### 💻 **Multi-Language Code Snippets**
Every pattern includes copy-paste ready code in:
- JavaScript (ES6+)
- Python 3
- Go
- PHP
- Java

No more translating regex syntax between languages — just copy and use.

### 📊 **Honest Edge Case Documentation**
Each recipe shows:
- ✅ What it **matches** (with examples)
- ❌ What it **doesn't match** (with explanations)

Real documentation that tells you the limitations, not just the happy path.

### 🔍 **Live Pattern Testing**
- Real-time match highlighting with color-coded results
- Pattern explanation engine that breaks down each token
- Toggle regex flags (global, case-insensitive, multiline, etc.)
- Instant feedback as you edit patterns or test strings

### 🎨 **Beautiful, Accessible Design**
- Clean, minimal interface inspired by Linear and Stripe
- Dark mode with perfect contrast ratios (WCAG AA compliant)
- Fully keyboard accessible
- Responsive design (mobile, tablet, desktop)

### 🔗 **Share & Save**
- Shareable URLs for both recipes and custom patterns
- Local history of your recent patterns
- One-click copy for patterns and code snippets

---

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/rehan-devs/regex-recipes.git
cd regex-recipes

# Install dependencies
npm install

# Start development server
npm run dev
```

---

## 📦 Build for Production

```bash
# Create optimized production build
npm run build

# Preview production build locally
npm run preview
```

The `dist/` folder will contain your production-ready static files.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| React 18 | UI framework |
| TypeScript | Type safety |
| Vite | Build tool & dev server |
| Tailwind CSS | Utility-first styling |
| Zustand | Lightweight state management |
| React Router v6 | Client-side routing |
| Lucide React | Icon library |

---

## 📂 Project Structure

```plaintext
regex-recipes/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── layout/          # Header, Footer
│   │   ├── ui/              # Button, Card, Badge, Toast, etc.
│   │   ├── recipes/         # Recipe grid, detail, search
│   │   ├── playground/      # Pattern tester components
│   │   └── snippets/        # Code block display
│   ├── pages/               # Page-level components
│   ├── data/
│   │   └── recipes.ts       # All 30+ regex recipes
│   ├── stores/              # Zustand state stores
│   ├── utils/               # Logic & Pattern tokenizer
│   └── styles/
│       └── globals.css
├── package.json
└── vite.config.ts
```

---

## 🎨 Design Philosophy

### What This Is NOT

- ❌ Futuristic cyber/neon aesthetics
- ❌ Excessive gradients and glassmorphism
- ❌ Over-animated "tech bro" UI
- ❌ Generic landing page templates

### What This IS

- ✅ Clean, purposeful design (Linear.app meets Stripe docs)
- ✅ Proper whitespace and breathing room
- ✅ Subtle shadows and micro-interactions
- ✅ Design that gets out of the way

**Color Palette:**

- **Light mode:** Warm whites (`#FAFAFA`), soft grays, orange accent (`#F97316`)
- **Dark mode:** True darks (`#0A0A0A`), subtle borders (`#262626`)

---

## 📚 Example Recipes

| Recipe | Pattern | Use Case |
|---|---|---|
| Email Address | `[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}` | Standard validation |
| URL | `https?://[^\s]+` | Extract HTTP/HTTPS links |
| Hex Color | `#(?:[0-9a-fA-F]{3}){1,2}\b` | CSS color codes |
| JWT Token | `eyJ[A-Za-z0-9\-_]+\.eyJ[A-Za-z0-9\-_]+\.[A-Za-z0-9\-_]+` | Security tokens |

---

## 🤝 Contributing

Contributions are welcome! Edit `src/data/recipes.ts` to add new recipes:

```typescript
{
  slug: 'your-recipe-name',
  name: 'Display Name',
  icon: '📝',
  category: 'validation', // or extraction, formatting, parsing, security
  description: 'Short one-line description',
  pattern: 'your-regex-pattern-here',
  defaultFlags: 'g',
  sampleTestString: 'Sample text with examples\nThat should match',
  edgeCases: [
    { input: 'valid-input', shouldMatch: true, explanation: 'Why it matches' },
    { input: 'invalid', shouldMatch: false, explanation: 'Why it fails' },
  ],
  codeSnippets: {
    javascript: '/* your JS code */',
    python: '# your Python code',
    go: '// your Go code',
    php: '<?php /* your PHP code */',
    java: '// your Java code',
  },
  tags: ['keyword1', 'keyword2'],
  difficulty: 'beginner', // or intermediate, advanced
}
```

---

## 📧 Contact

Created by **Rehan** — [GitHub](https://github.com/rehan-devs) | [Website](https://rehandevs.vercel.app/)

⭐ **If you find this useful, please star the repo!**

---

## 🗺️ Roadmap

- [ ] Generate from Examples – AI-powered pattern generation
- [ ] Export Options – Download recipes as JSON/YAML
- [ ] User Accounts – Save and sync favorite recipes
- [ ] Community Marketplace – User-submitted recipe gallery
- [ ] Browser Extension – Quick access from any tab
- [ ] VS Code Extension – Integration directly in your editor
- [ ] Regex Debugger – Step-through pattern visualization

---

<p align="center">Made with ❤️ and <b>regex</b></p>
<!-- gitpulse:contribution index="1" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="2" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="3" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="4" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="5" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="6" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="7" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="8" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="9" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="10" timestamp="2026-05-10" -->
<!-- gitpulse:contribution index="11" timestamp="2026-05-12" -->
<!-- gitpulse:contribution index="12" timestamp="2026-05-12" -->
<!-- gitpulse:contribution index="13" timestamp="2026-05-12" -->
<!-- gitpulse:contribution index="14" timestamp="2026-05-12" -->
<!-- gitpulse:contribution index="15" timestamp="2026-05-12" -->
<!-- gitpulse:contribution index="16" timestamp="2026-05-12" -->
<!-- gitpulse:contribution index="17" timestamp="2026-05-12" -->
<!-- gitpulse:contribution index="18" timestamp="2026-05-12" -->
<!-- gitpulse:contribution index="19" timestamp="2026-05-12" -->
<!-- gitpulse:contribution index="20" timestamp="2026-05-12" -->
<!-- gitpulse:contribution index="21" timestamp="2026-05-16" -->
<!-- gitpulse:contribution index="22" timestamp="2026-05-16" -->
<!-- gitpulse:contribution index="23" timestamp="2026-05-16" -->
<!-- gitpulse:contribution index="24" timestamp="2026-05-16" -->
<!-- gitpulse:contribution index="25" timestamp="2026-05-16" -->
<!-- gitpulse:contribution index="26" timestamp="2026-05-16" -->
<!-- gitpulse:contribution index="27" timestamp="2026-05-16" -->
<!-- gitpulse:contribution index="28" timestamp="2026-05-16" -->
<!-- gitpulse:contribution index="29" timestamp="2026-05-16" -->
<!-- gitpulse:contribution index="30" timestamp="2026-05-16" -->
<!-- gitpulse:contribution index="31" timestamp="2026-05-25" -->
<!-- gitpulse:contribution index="32" timestamp="2026-05-25" -->
<!-- gitpulse:contribution index="33" timestamp="2026-05-25" -->
<!-- gitpulse:contribution index="34" timestamp="2026-05-25" -->
<!-- gitpulse:contribution index="35" timestamp="2026-05-25" -->
<!-- gitpulse:contribution index="36" timestamp="2026-05-25" -->
<!-- gitpulse:contribution index="37" timestamp="2026-05-25" -->
<!-- gitpulse:contribution index="38" timestamp="2026-05-25" -->
<!-- gitpulse:contribution index="39" timestamp="2026-05-25" -->
<!-- gitpulse:contribution index="40" timestamp="2026-05-25" -->
<!-- gitpulse:contribution index="41" timestamp="2026-05-29" -->
<!-- gitpulse:contribution index="42" timestamp="2026-05-29" -->
<!-- gitpulse:contribution index="43" timestamp="2026-05-29" -->
<!-- gitpulse:contribution index="44" timestamp="2026-05-29" -->
<!-- gitpulse:contribution index="45" timestamp="2026-05-29" -->
<!-- gitpulse:contribution index="46" timestamp="2026-05-29" -->
<!-- gitpulse:contribution index="47" timestamp="2026-05-29" -->
<!-- gitpulse:contribution index="48" timestamp="2026-05-29" -->
<!-- gitpulse:contribution index="49" timestamp="2026-05-29" -->
<!-- gitpulse:contribution index="50" timestamp="2026-05-29" -->
<!-- gitpulse:contribution index="51" timestamp="2026-06-07" -->
<!-- gitpulse:contribution index="52" timestamp="2026-06-07" -->
<!-- gitpulse:contribution index="53" timestamp="2026-06-07" -->
<!-- gitpulse:contribution index="54" timestamp="2026-06-07" -->
<!-- gitpulse:contribution index="55" timestamp="2026-06-07" -->
<!-- gitpulse:contribution index="56" timestamp="2026-06-07" -->
<!-- gitpulse:contribution index="57" timestamp="2026-06-07" -->
<!-- gitpulse:contribution index="58" timestamp="2026-06-07" -->
<!-- gitpulse:contribution index="59" timestamp="2026-06-07" -->
<!-- gitpulse:contribution index="60" timestamp="2026-06-07" -->
<!-- gitpulse:contribution index="61" timestamp="2026-06-09" -->
<!-- gitpulse:contribution index="62" timestamp="2026-06-09" -->
<!-- gitpulse:contribution index="63" timestamp="2026-06-09" -->
<!-- gitpulse:contribution index="64" timestamp="2026-06-09" -->
<!-- gitpulse:contribution index="65" timestamp="2026-06-09" -->
<!-- gitpulse:contribution index="66" timestamp="2026-06-09" -->
<!-- gitpulse:contribution index="67" timestamp="2026-06-09" -->
<!-- gitpulse:contribution index="68" timestamp="2026-06-09" -->
<!-- gitpulse:contribution index="69" timestamp="2026-06-09" -->
<!-- gitpulse:contribution index="70" timestamp="2026-06-09" --><!-- gitpulse:contribution index="1788143303" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788191485" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788211108" timestamp="2026-08-31" -->
<!-- gitpulse:contribution index="1788226751" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788268000" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788289961" timestamp="2026-09-01" -->
<!-- gitpulse:contribution index="1788310149" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788352454" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788376403" timestamp="2026-09-02" -->
<!-- gitpulse:contribution index="1788397050" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788439027" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788462375" timestamp="2026-09-03" -->
<!-- gitpulse:contribution index="1788482818" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788525054" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788547747" timestamp="2026-09-04" -->
<!-- gitpulse:contribution index="1788568650" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788608343" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788630903" timestamp="2026-09-05" -->
<!-- gitpulse:contribution index="1788654886" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788695898" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788717683" timestamp="2026-09-06" -->
<!-- gitpulse:contribution index="1788741701" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788789529" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788809759" timestamp="2026-09-07" -->
<!-- gitpulse:contribution index="1788828865" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788871081" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788894928" timestamp="2026-09-08" -->
<!-- gitpulse:contribution index="1788915842" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1788957878" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1788980703" timestamp="2026-09-09" -->
<!-- gitpulse:contribution index="1789001467" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789044172" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789066623" timestamp="2026-09-10" -->
<!-- gitpulse:contribution index="1789087789" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789130233" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789153134" timestamp="2026-09-11" -->
<!-- gitpulse:contribution index="1789174496" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789214298" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789236364" timestamp="2026-09-12" -->
<!-- gitpulse:contribution index="1789259850" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789304809" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789324368" timestamp="2026-09-13" -->
<!-- gitpulse:contribution index="1789346683" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789397059" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789416567" timestamp="2026-09-14" -->
<!-- gitpulse:contribution index="1789434625" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789477737" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789500708" timestamp="2026-09-15" -->
<!-- gitpulse:contribution index="1789520794" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789564169" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789586558" timestamp="2026-09-16" -->
<!-- gitpulse:contribution index="1789607120" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789650195" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789673617" timestamp="2026-09-17" -->
<!-- gitpulse:contribution index="1789693360" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789735415" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789757561" timestamp="2026-09-18" -->
<!-- gitpulse:contribution index="1789779525" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789820222" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789842318" timestamp="2026-09-19" -->
<!-- gitpulse:contribution index="1789864780" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789908716" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789928961" timestamp="2026-09-20" -->
<!-- gitpulse:contribution index="1789951837" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790002273" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790021763" timestamp="2026-09-21" -->
<!-- gitpulse:contribution index="1790040365" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790082412" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790105657" timestamp="2026-09-22" -->
<!-- gitpulse:contribution index="1790126129" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790169715" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790191594" timestamp="2026-09-23" -->
<!-- gitpulse:contribution index="1790211935" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790255625" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790279274" timestamp="2026-09-24" -->
<!-- gitpulse:contribution index="1790298519" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790342139" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790365816" timestamp="2026-09-25" -->
<!-- gitpulse:contribution index="1790385107" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790426431" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790449276" timestamp="2026-09-26" -->
<!-- gitpulse:contribution index="1790471116" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790515932" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790537560" timestamp="2026-09-27" -->
<!-- gitpulse:contribution index="1790558664" timestamp="2026-09-28" -->
<!-- gitpulse:contribution index="1790612883" timestamp="2026-09-28" -->
<!-- gitpulse:contribution index="1790648934" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790692658" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790713628" timestamp="2026-09-29" -->
<!-- gitpulse:contribution index="1790733021" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790779060" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790800386" timestamp="2026-09-30" -->
<!-- gitpulse:contribution index="1790819298" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790867180" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790887687" timestamp="2026-10-01" -->
<!-- gitpulse:contribution index="1790906451" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790951258" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790972510" timestamp="2026-10-02" -->
<!-- gitpulse:contribution index="1790991810" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791032549" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791054027" timestamp="2026-10-03" -->
<!-- gitpulse:contribution index="1791080685" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791121310" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791141106" timestamp="2026-10-04" -->
<!-- gitpulse:contribution index="1791164219" timestamp="2026-10-05" -->
<!-- gitpulse:contribution index="1791218913" timestamp="2026-10-05" -->
<!-- gitpulse:contribution index="1791254502" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791297903" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791319662" timestamp="2026-10-06" -->
<!-- gitpulse:contribution index="1791338763" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791385532" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791406812" timestamp="2026-10-07" -->
<!-- gitpulse:contribution index="1791426703" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791472416" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791493330" timestamp="2026-10-08" -->
<!-- gitpulse:contribution index="1791514050" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791557927" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791578001" timestamp="2026-10-09" -->
<!-- gitpulse:contribution index="1791597935" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791641646" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791661590" timestamp="2026-10-10" -->
<!-- gitpulse:contribution index="1791682416" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791729554" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791748498" timestamp="2026-10-11" -->
<!-- gitpulse:contribution index="1791770643" timestamp="2026-10-12" -->
<!-- gitpulse:contribution index="1791825808" timestamp="2026-10-12" -->
<!-- gitpulse:contribution index="1791861672" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791905733" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791925166" timestamp="2026-10-13" -->
<!-- gitpulse:contribution index="1791941755" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1791983934" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1792007919" timestamp="2026-10-14" -->
<!-- gitpulse:contribution index="1792026763" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792069473" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792093317" timestamp="2026-10-15" -->
<!-- gitpulse:contribution index="1792112399" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792155670" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792178359" timestamp="2026-10-16" -->
<!-- gitpulse:contribution index="1792199030" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792238309" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792260589" timestamp="2026-10-17" -->
<!-- gitpulse:contribution index="1792283961" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792326416" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792348060" timestamp="2026-10-18" -->
<!-- gitpulse:contribution index="1792370953" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792423040" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792443169" timestamp="2026-10-19" -->
<!-- gitpulse:contribution index="1792460129" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792502458" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792525788" timestamp="2026-10-20" -->
<!-- gitpulse:contribution index="1792545470" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792589213" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792612520" timestamp="2026-10-21" -->
<!-- gitpulse:contribution index="1792631622" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792675684" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792698284" timestamp="2026-10-22" -->
<!-- gitpulse:contribution index="1792717979" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792760699" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792784820" timestamp="2026-10-23" -->
<!-- gitpulse:contribution index="1792804935" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792844840" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792866925" timestamp="2026-10-24" -->
<!-- gitpulse:contribution index="1792889421" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792933060" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792953830" timestamp="2026-10-25" -->
<!-- gitpulse:contribution index="1792976318" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793026303" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793048018" timestamp="2026-10-26" -->
<!-- gitpulse:contribution index="1793065750" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793109521" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793132792" timestamp="2026-10-27" -->
<!-- gitpulse:contribution index="1793152881" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793199108" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793220402" timestamp="2026-10-28" -->
<!-- gitpulse:contribution index="1793239581" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793285818" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793307154" timestamp="2026-10-29" -->
<!-- gitpulse:contribution index="1793327069" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793371815" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793391866" timestamp="2026-10-30" -->
<!-- gitpulse:contribution index="1793412091" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793456273" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793475838" timestamp="2026-10-31" -->
<!-- gitpulse:contribution index="1793497889" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793544308" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793563909" timestamp="2026-11-01" -->
<!-- gitpulse:contribution index="1793585218" timestamp="2026-11-02" -->
<!-- gitpulse:contribution index="1793641810" timestamp="2026-11-02" -->
<!-- gitpulse:contribution index="1793677803" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793720980" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793741388" timestamp="2026-11-03" -->
<!-- gitpulse:contribution index="1793760889" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793807846" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793828761" timestamp="2026-11-04" -->
<!-- gitpulse:contribution index="1793848227" timestamp="2026-11-05" -->
<!-- gitpulse:contribution index="1793895011" timestamp="2026-11-05" -->
<!-- gitpulse:contribution index="1793934668" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1793979587" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1793999794" timestamp="2026-11-06" -->
<!-- gitpulse:contribution index="1794018734" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794062437" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794081183" timestamp="2026-11-07" -->
<!-- gitpulse:contribution index="1794103399" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794149172" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794168733" timestamp="2026-11-08" -->
<!-- gitpulse:contribution index="1794190957" timestamp="2026-11-09" -->
<!-- gitpulse:contribution index="1794284953" timestamp="2026-11-10" -->
<!-- gitpulse:contribution index="1794326782" timestamp="2026-11-10" -->
<!-- gitpulse:contribution index="1794364320" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794412315" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794436130" timestamp="2026-11-11" -->
<!-- gitpulse:contribution index="1794454624" timestamp="2026-11-12" -->
<!-- gitpulse:contribution index="1794501309" timestamp="2026-11-12" -->
<!-- gitpulse:contribution index="1794539320" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794585318" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794606521" timestamp="2026-11-13" -->
<!-- gitpulse:contribution index="1794624869" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794667574" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794687947" timestamp="2026-11-14" -->
<!-- gitpulse:contribution index="1794709438" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794756124" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794775780" timestamp="2026-11-15" -->
<!-- gitpulse:contribution index="1794796459" timestamp="2026-11-16" -->
<!-- gitpulse:contribution index="1794851849" timestamp="2026-11-16" -->
<!-- gitpulse:contribution index="1794891437" timestamp="2026-11-17" -->
<!-- gitpulse:contribution index="1794936179" timestamp="2026-11-17" -->
<!-- gitpulse:contribution index="1794974488" timestamp="2026-11-18" -->
<!-- gitpulse:contribution index="1795021030" timestamp="2026-11-18" -->
<!-- gitpulse:contribution index="1795060693" timestamp="2026-11-19" -->
<!-- gitpulse:contribution index="1795107818" timestamp="2026-11-19" -->
<!-- gitpulse:contribution index="1795146712" timestamp="2026-11-20" -->
<!-- gitpulse:contribution index="1795192945" timestamp="2026-11-20" -->
<!-- gitpulse:contribution index="1795232691" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795276465" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795296419" timestamp="2026-11-21" -->
<!-- gitpulse:contribution index="1795315771" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795362945" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795383272" timestamp="2026-11-22" -->
<!-- gitpulse:contribution index="1795404632" timestamp="2026-11-23" -->
<!-- gitpulse:contribution index="1795463473" timestamp="2026-11-23" -->
<!-- gitpulse:contribution index="1795502767" timestamp="2026-11-24" -->
<!-- gitpulse:contribution index="1795548012" timestamp="2026-11-24" -->
<!-- gitpulse:contribution index="1795583608" timestamp="2026-11-25" -->
<!-- gitpulse:contribution index="1795631154" timestamp="2026-11-25" -->
<!-- gitpulse:contribution index="1795668129" timestamp="2026-11-26" -->
<!-- gitpulse:contribution index="1795716479" timestamp="2026-11-26" -->
<!-- gitpulse:contribution index="1795754836" timestamp="2026-11-27" -->
<!-- gitpulse:contribution index="1795801858" timestamp="2026-11-27" -->
<!-- gitpulse:contribution index="1795840297" timestamp="2026-11-28" -->
<!-- gitpulse:contribution index="1795883886" timestamp="2026-11-28" -->
<!-- gitpulse:contribution index="1795922923" timestamp="2026-11-29" -->
<!-- gitpulse:contribution index="1795970617" timestamp="2026-11-29" -->
<!-- gitpulse:contribution index="1796010993" timestamp="2026-11-30" -->
<!-- gitpulse:contribution index="1796071795" timestamp="2026-11-30" -->
<!-- gitpulse:contribution index="1796124595" timestamp="2026-12-01" -->
<!-- gitpulse:contribution index="1796218492" timestamp="2026-12-02" -->
<!-- gitpulse:contribution index="1796320274" timestamp="2026-12-03" -->
<!-- gitpulse:contribution index="1796383567" timestamp="2026-12-04" -->
<!-- gitpulse:contribution index="1796425148" timestamp="2026-12-04" -->
<!-- gitpulse:contribution index="1796443924" timestamp="2026-12-05" -->
<!-- gitpulse:contribution index="1796489366" timestamp="2026-12-05" -->
<!-- gitpulse:contribution index="1796528480" timestamp="2026-12-06" -->
<!-- gitpulse:contribution index="1796575743" timestamp="2026-12-06" -->
<!-- gitpulse:contribution index="1796615984" timestamp="2026-12-07" -->
<!-- gitpulse:contribution index="1796678748" timestamp="2026-12-07" -->
<!-- gitpulse:contribution index="1796716857" timestamp="2026-12-08" -->
<!-- gitpulse:contribution index="1796780379" timestamp="2026-12-09" -->
<!-- gitpulse:contribution index="1796857537" timestamp="2026-12-09" -->
<!-- gitpulse:contribution index="1796951242" timestamp="2026-12-11" -->
<!-- gitpulse:contribution index="1797037823" timestamp="2026-12-12" -->
<!-- gitpulse:contribution index="1797118942" timestamp="2026-12-12" -->
<!-- gitpulse:contribution index="1797204571" timestamp="2026-12-13" -->
<!-- gitpulse:contribution index="1797309049" timestamp="2026-12-15" -->
<!-- gitpulse:contribution index="1797391725" timestamp="2026-12-16" -->
<!-- gitpulse:contribution index="1797446357" timestamp="2026-12-16" -->
<!-- gitpulse:contribution index="1797476452" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797519133" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797538667" timestamp="2026-12-17" -->
<!-- gitpulse:contribution index="1797558997" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797604865" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797625127" timestamp="2026-12-18" -->
<!-- gitpulse:contribution index="1797645245" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797688310" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797708624" timestamp="2026-12-19" -->
<!-- gitpulse:contribution index="1797730824" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797775475" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797796036" timestamp="2026-12-20" -->
<!-- gitpulse:contribution index="1797817745" timestamp="2026-12-21" -->
<!-- gitpulse:contribution index="1797874522" timestamp="2026-12-21" -->
<!-- gitpulse:contribution index="1797910857" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797953647" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797974067" timestamp="2026-12-22" -->
<!-- gitpulse:contribution index="1797995087" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798039829" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798059856" timestamp="2026-12-23" -->
<!-- gitpulse:contribution index="1798081213" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798125967" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798146049" timestamp="2026-12-24" -->
<!-- gitpulse:contribution index="1798167234" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798212514" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798232815" timestamp="2026-12-25" -->
<!-- gitpulse:contribution index="1798253168" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798296046" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798314950" timestamp="2026-12-26" -->
<!-- gitpulse:contribution index="1798337746" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798383863" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798402919" timestamp="2026-12-27" -->
<!-- gitpulse:contribution index="1798425594" timestamp="2026-12-28" -->
<!-- gitpulse:contribution index="1798482841" timestamp="2026-12-28" -->
<!-- gitpulse:contribution index="1798518803" timestamp="2026-12-29" -->
<!-- gitpulse:contribution index="1798560821" timestamp="2026-12-29" -->
<!-- gitpulse:contribution index="1798600485" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798645939" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798667295" timestamp="2026-12-30" -->
<!-- gitpulse:contribution index="1798687511" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798732743" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798753675" timestamp="2026-12-31" -->
<!-- gitpulse:contribution index="1798774276" timestamp="2027-01-01" -->
<!-- gitpulse:contribution index="1798820540" timestamp="2027-01-01" -->
<!-- gitpulse:contribution index="1798859081" timestamp="2027-01-02" -->
<!-- gitpulse:contribution index="1798902333" timestamp="2027-01-02" -->
