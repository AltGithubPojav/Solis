# 🌅 Solis

**A sleek, zero-bloat iOS hybrid AI workspace built in SwiftUI.**  
Solis pairs a persistent, RAM-conscious `WKWebView` lane with native spring physics, quiet-luxury Sunset Sky theming, and an optional API router—designed to fly even on older iPhones.

---

## ✨ Why Solis?

Most iOS AI apps force you into one of two compromises:
* **Bloated native wrappers** that eat memory, stutter on older devices, and bury you in unnecessary dependencies.
* **API-only clients** that lock you out of your existing logged-in web sessions and subscriptions.

**Solis takes a hybrid approach.** It keeps your real web sessions fast and intact inside a single, carefully managed `WKWebView`, while wrapping the entire experience in a lightweight, customizable SwiftUI interface that feels genuinely native.

---

## 🚀 Key Features

### ⚡ Single-WKWebView Performance Architecture
* **Session Persistence:** Stay logged into your existing web AI accounts without constantly re-authenticating or juggling API keys.
* **Memory-Warning Recovery:** Built to handle iOS RAM pressure gracefully—recovering cleanly if the system reclaims background web content instead of crashing or hanging.
* **Zero-Bloat Footprint:** Minimal third-party dependencies mean faster launches, lower RAM usage, and smoother everyday performance across both newer and older iPhones.

### 🎨 Quiet-Luxury Sunset Sky Theming
* **Serializable `ThemeConfig`:** Every color, contrast pill, and surface tone is driven by a clean, customizable theme configuration you can tweak or share.
* **Sunset-Inspired Palette:** Warm amber, soft peach, and muted lavender tones balanced for effortless readability day or night.
* **Adaptive Contrast:** Automatically adjusts text and pill contrast so UI elements stay crisp and legible over any backdrop.

### 🌊 Native SwiftUI Motion & Edge Glow
* **Spring-Based Physics:** Fluid, tactile transitions and interactions built purely with native SwiftUI animations—no heavy animation libraries required.
* **Dynamic Edge Glow (`EdgeGlowBorderView`):** Subtle, responsive border illumination that brings the workspace to life without distracting from your prompts.
* **Accessibility Guardrails:** Respects system **Reduce Motion** and **Low Power Mode** settings automatically so animations scale back whenever needed to save battery or improve comfort.

### 🔀 Hybrid API Router (Optional)
* **Flexible Workflow:** Use the web lane as your primary workspace, or optionally plug in an API router for quick fallback requests and side-by-side experimentation.
* **You Own Your Setup:** No forced accounts, no hidden telemetry, and no locked-in cloud backends.

### 🛠️ Clean Open-Source Engineering
* **XcodeGen (`project.yml`) Ready:** Reproducible Xcode project generation with clean, human-readable configuration.
* **GitHub Actions CI:** Automated `.ipa` build workflows so you can verify builds stay green and sideload cleanly.
* **MIT Licensed:** Fork it, inspect every line, customize the themes, and make it your own.

---

## 🗺️ Roadmap

- [x] Standalone open-source repository setup
- [ ] Core `ThemeConfig` & Sunset Sky onboarding theme picker
- [ ] `EdgeGlowBorderView` & lightweight `BareBonesAIView` web lane
- [ ] Full `WKWebView` lifecycle & memory-warning recovery polish
- [ ] Accessibility polish (Reduce Motion, Low Power Mode, Dynamic Type/contrast)
- [ ] Optional API router & fallback logic
- [ ] Public `.ipa` release via GitHub Actions

---

## 🤝 Contributing

Solis is actively evolving. Once the core architecture is stabilized, pull requests, theme presets, bug reports, and ideas from other iOS tinkerers are warmly welcome.

---

## 📄 License

Released under the **MIT License**. See `LICENSE` for details.
