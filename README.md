<div align="center">

<img src="https://neoxsoftworks.eu/photos/neoxcristmaslogo.png" width="88" alt="Nucleus UI logo">

# Nucleus UI

**A clean, modern dark UI library for Roblox scripts & hubs.**

One-line setup · 30+ elements · 14 themes · key system · saved configs · full mobile support

![version](https://img.shields.io/badge/version-4.14.1-a78bfa)
![license](https://img.shields.io/badge/license-proprietary-8b5cf6)
![made by](https://img.shields.io/badge/made%20by-NEOX%20HUB-6f6b82)

</div>

---

## About

Nucleus UI gives your script a dark, clean window with a sidebar, every common control, auto-saved configs, notifications, a key system, and helpers for the boring parts of script making. It scales down cleanly on phones and stays out of the way of the game.

## Quick start

Paste this into your executor. Every control is one line — title first, then the values, then the function.

```lua
local Nucleus = loadstring(game:HttpGet("https://github.com/hassanxzayn-lua/Nucleus-UI/releases/latest/download/NucleusUI.lua"))()

local Window = Nucleus:CreateWindow({ Title = "My Hub", Author = "by me" })

local Main = Window:Tab("Main", "house")

Main:Section("Player")

Main:Toggle("Auto farm", false, function(on)
    print("Auto farm:", on)
end)

Main:Slider("Walk speed", 16, 100, 16, function(value)
    local humanoid = Nucleus.Utils.GetHumanoid()
    if humanoid then humanoid.WalkSpeed = value end
end)

Main:Dropdown("Mode", { "Fast", "Safe" }, "Fast", function(option)
    print("Mode:", option)
end)

Main:Button("Say hi", function()
    Nucleus:Notify("Hi!", "The button works", "Success")
end)

Window:SettingsTab()
```

## Features

- **One-line setup** — `Main:Toggle("Fly", false, function(on) end)`. The table form works too.
- **30+ elements** — toggles, sliders, dropdowns, inputs, keybinds, colour pickers, steppers, progress bars, stats, code blocks, consoles, player pickers and more.
- **14 themes** — Violet by default, plus Mono, Light, Obsidian and more. Any accent colour on top.
- **Key system** — an optional key screen before the window opens, with your own keys or a check function.
- **Saved configs** — flags save and load automatically, with export and import.
- **Notifications** — clean, simple toasts with success / warning / error / loading types.
- **Home & Membership** — a built-in Home tab, socials, donations and a membership key panel.
- **Mobile first** — phones get a compact, scaled layout that leaves the game visible, plus an open button.
- **Clear errors** — when your callback breaks, Nucleus UI tells you which element and which line.
- **Helpers** — loops that stop by themselves, player helpers, teleports, server hop.

## Documentation

Full docs — every element, option and method — are here:

**[📖 Read the docs](https://neoxsoftworks.eu/Nucleus-UI)**

## License

Nucleus UI is the property of **NEOX HUB**. You are free to use it in your own scripts and hubs, including paid and private ones. **Modifying, re-uploading, rebranding, or reselling the library itself is strictly prohibited.** See [LICENSE](LICENSE) for the full terms.

Always load Nucleus UI from this official repository — do not host your own copy.

---

<div align="center">

Made by **NEOX HUB** · © 2026 NEOX HUB. All rights reserved.

</div>
