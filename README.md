# 🔐 Password Strength Checker

A modern, responsive password strength checker and generator built with vanilla HTML, CSS, and JavaScript. No dependencies, no frameworks — just clean, fast code.

## ✨ Features

### Password Strength Analysis
- **Real-time strength meter** with visual progress bar
- **Color-coded feedback**: Red (Weak) → Yellow (Fair) → Blue (Good) → Green (Strong)
- **Detailed score display**: See exactly how your password ranks (1-5)

### Requirements Checklist
Live checklist showing which criteria your password meets:
- ✅ Minimum 8 characters
- ✅ Uppercase letters (A-Z)
- ✅ Lowercase letters (a-z)
- ✅ Numbers (0-9)
- ✅ Special characters (!@#$%^&*...)

### Password Generator
- **One-click generation** of strong, secure passwords
- **16-character length** with guaranteed complexity
- **Copy to clipboard** functionality with visual feedback
- **Auto-fills** the strength checker for instant validation

### User Experience
- **Show/Hide password** toggle for easy editing
- **Smooth animations** throughout the interface
- **Toast notifications** for actions (copy, etc.)
- **Fully responsive** — works on mobile, tablet, and desktop
- **Gradient design** with modern purple/blue theme

## 🚀 Live Demo

**[View Live Demo →](https://shabbirraju19-hue.github.io/password-strength-checker/)**

## 📸 Screenshot

![Password Strength Checker](screenshot.png)

## 🛠️ Technologies Used

- **HTML5** — Semantic structure
- **CSS3** — Modern styling with Flexbox, Grid, and animations
- **Vanilla JavaScript** — No frameworks or libraries
- **GitHub Pages** — Free hosting

## 📦 Installation

Simply clone this repository and open `index.html` in your browser:

```bash
git clone https://github.com/shabbirraju19-hue/password-strength-checker.git
cd password-strength-checker
open index.html
```

Or just download the `index.html` file — it's completely self-contained!

## 🔧 How It Works

### Strength Calculation
The password strength is calculated based on 5 criteria:
1. **Length** (8+ characters) — base requirement
2. **Uppercase letters** — adds complexity
3. **Lowercase letters** — adds complexity
4. **Numbers** — adds entropy
5. **Special characters** — maximum security

**Scoring:**
- 1-2 criteria met = **Weak** 🔴
- 3 criteria met = **Fair** 🟡
- 4 criteria met = **Good** 🔵
- 5 criteria met = **Strong** 🟢

### Password Generation Algorithm
The generator ensures a truly strong password by:
1. Including at least one character from each category
2. Filling remaining length with random characters
3. Shuffling the result to avoid predictable patterns
4. Producing a 16-character password with high entropy

## 📱 Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## 🔒 Security Notes

- **No data leaves your browser** — all processing is client-side
- **No passwords are stored** — everything happens in memory
- **No external dependencies** — reduces attack surface
- **HTTPS recommended** — for production deployments

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Credits

Created with 💜 by [Shabbir](https://github.com/shabbirraju19-hue)

---

**Star ⭐ this repo if you found it helpful!**