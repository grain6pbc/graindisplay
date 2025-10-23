# GrainDisplay: Universal Display Management System

**Part of the Grain Network ecosystem**

GrainDisplay is a universal display configuration and management system for Grain Network devices, providing unified control over resolution, scaling, color temperature, brightness, and display modes across desktop, mobile, and embedded platforms.

## Features

### Core Display Management
- **Resolution Management**: Dynamic resolution detection and switching
- **Fractional Scaling**: HiDPI-aware font and UI scaling
- **Multi-Monitor Support**: Coordinate multiple displays with independent settings
- **Color Temperature**: Warm lighting profiles (Night Light, wlsunset integration)
- **Brightness Control**: Adaptive and manual brightness adjustment
- **Display Rotation**: Portrait/landscape orientation management

### Platform Support
- **GNOME**: Native integration via `gsettings` and D-Bus
- **Sway/Wayland**: Support for wlroots-based compositors
- **X11**: Traditional X.Org display server support
- **Android (GrainOS)**: Mobile display management for Graindroid Phone
- **E-ink Displays**: Specialized support for Inkplate and similar devices

### Grain Network Integration
- **Template/Personal Split**: Shared default configs with per-user overrides
- **Graindaemon Integration**: Run as S6-supervised daemon
- **Grainclay Deployment**: Immutable configuration paths
- **Cross-Device Sync**: Share display preferences across Grain devices

## Architecture

```
graindisplay/
├── src/graindisplay/
│   ├── core.clj              # Core display detection and management
│   ├── gnome.clj              # GNOME-specific integrations
│   ├── wayland.clj            # Wayland compositor support
│   ├── x11.clj                # X11/Xrandr support
│   ├── android.clj            # Android display APIs
│   ├── eink.clj               # E-ink display optimizations
│   └── profiles.clj           # Display profile management
├── config/
│   ├── graindisplay.template.edn  # Default configuration template
│   └── profiles/              # Predefined display profiles
│       ├── desktop-hidpi.edn
│       ├── laptop-standard.edn
│       ├── graindroid-vision.edn
│       └── graindroid-ink.edn
├── scripts/
│   ├── display-info.bb        # Query display capabilities
│   ├── set-resolution.bb      # Change resolution and scaling
│   ├── toggle-nightlight.bb   # Toggle warm lighting
│   └── rotate-display.bb      # Rotate display orientation
└── systemd/
    └── graindisplay.service   # Systemd user service for daemon mode
```

## Configuration

### Template Configuration
```clojure
{:display
 {:detection {:method :auto  ; :auto, :gnome, :wayland, :x11
              :refresh-interval 5000}
  
  :primary
  {:resolution :auto          ; :auto or [width height]
   :scaling 1.5               ; Fractional scaling factor
   :refresh-rate :highest     ; :highest, :lowest, or specific Hz
   :rotation :normal}         ; :normal, :left, :right, :inverted
  
  :color
  {:night-light true
   :temperature 2000          ; 1000-6500K (warmer = lower)
   :schedule :manual          ; :manual, :automatic, :sunset-to-sunrise
   :transition-duration 30}   ; seconds
  
  :brightness
  {:auto-adjust false
   :level 0.8                 ; 0.0-1.0
   :dim-on-idle true
   :idle-timeout 300}         ; seconds
  
  :profiles
  {:active :desktop-work
   :definitions
   {:desktop-work
    {:resolution [1680 1050]
     :scaling 1.75
     :night-light true
     :temperature 2000}
    
    :presentation
    {:resolution [1920 1080]
     :scaling 1.0
     :night-light false
     :brightness 1.0}
    
    :graindroid-vision
    {:resolution [2560 1440]  ; OLED display
     :scaling 2.0
     :night-light true
     :temperature 2500}
    
    :graindroid-ink
    {:resolution [1404 1872]  ; E-ink display
     :refresh-mode :text       ; :text, :image, :video
     :night-light false
     :brightness 0.0}}}}}
```

## Usage

### CLI Scripts

#### Get Display Information
```bash
bb scripts/display-info.bb
# Output:
# Display: eDP-2
# Current: 1704x1065 @ 164.86Hz
# Scaling: 1.5x
# Night Light: enabled (2000K)
# Brightness: 80%
```

#### Set Resolution and Scaling
```bash
bb scripts/set-resolution.bb --width 1680 --height 1050 --scaling 1.75
```

#### Toggle Night Light
```bash
bb scripts/toggle-nightlight.bb --temperature 2000
```

#### Switch Display Profile
```bash
bb scripts/switch-profile.bb presentation
```

### Programmatic API

```clojure
(require '[graindisplay.core :as display])

;; Get current display info
(display/get-primary-info)
;; => {:name "eDP-2"
;;     :resolution [1704 1065]
;;     :scaling 1.5
;;     :refresh-rate 164.86
;;     :modes [[1680 1050] [1400 1050] ...]}

;; Set resolution and scaling
(display/set-resolution! {:width 1680
                          :height 1050
                          :scaling 1.75})

;; Enable night light
(display/set-night-light! {:enabled true
                           :temperature 2000
                           :schedule :manual})

;; Load a profile
(display/load-profile! :desktop-work)

;; Auto-detect and optimize
(display/optimize-for-device!)
```

## Graindroid Phone Integration

### Dual-Display Architecture
```clojure
{:graindroid
 {:displays
  {:vision
   {:type :oled
    :name "OLED HD Touchscreen"
    :resolution [2560 1440]
    :scaling 2.0
    :refresh-rate 120
    :color-depth 10}
   
   :ink
   {:type :eink
    :name "Inkplate 10 E-Paper"
    :resolution [1404 1872]
    :scaling 1.0
    :refresh-mode :text
    :color-depth 1}}
  
  :modes
  {:visionmode
   {:active-display :vision
    :night-light true
    :temperature 2500
    :brightness :auto}
   
   :inkmode
   {:active-display :ink
    :refresh-mode :text
    :night-light false
    :brightness 1.0}}}}
```

### GrainOS Mode Switching
```bash
# Switch to VisionMode (OLED)
bb scripts/grainphone-mode.bb vision

# Switch to InkMode (E-ink)
bb scripts/grainphone-mode.bb ink
```

## Daemon Mode

GrainDisplay can run as a persistent daemon to monitor display changes, apply profiles automatically, and sync settings across devices.

### Install Systemd Service
```bash
bb display:install
```

### Start/Stop Daemon
```bash
# Start daemon
systemctl --user start graindisplay

# Enable on boot
systemctl --user enable graindisplay

# Check status
systemctl --user status graindisplay
```

## Development

### Dependencies
```clojure
{:deps
 {org.clojure/clojure {:mvn/version "1.11.1"}
  org.clojure/core.async {:mvn/version "1.6.681"}
  org.clojure/tools.logging {:mvn/version "1.2.4"}
  babashka/process {:mvn/version "0.5.21"}}}
```

### Build
```bash
# Run tests
bb test

# Build standalone binary
bb uberjar
```

## Deployment

GrainDisplay is part of the Grain Network dual-deployment strategy:

- **GitHub**: https://github.com/grainpbc/graindisplay
- **Codeberg**: https://codeberg.org/grainpbc/graindisplay
- **Pages (GitHub)**: https://grainpbc.github.io/graindisplay/
- **Pages (Codeberg)**: https://grainpbc.codeberg.page/graindisplay/

## License

MPL-2.0 (Mozilla Public License 2.0) - See LICENSE file for details.

## Related Projects

- **grain-nightlight**: GNOME warm lighting daemon
- **graindaemon**: Universal S6/SixOS daemon framework
- **grainsource-gnome**: GNOME desktop configuration
- **grainsource-sway**: Sway/Wayland configuration archive
- **graindroid**: Open-hardware Android phone platform
- **grainwriter**: Modular laptop platform

---

**Part of the Grain Network** - Global Renewable technology for a sustainable future 🌾

