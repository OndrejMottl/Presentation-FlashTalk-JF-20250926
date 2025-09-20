# Flash Talk Presentation - Science School of Quantitative Ecology 2025

This repository contains a flash talk presentation for the Science School of Quantitative Ecology 2025, presented by the Laboratory of Quantitative Ecology (LoQE).

## About

This presentation was created using [Quarto](https://quarto.org/) and [Reveal.js](https://revealjs.com) framework, featuring:

- Custom LoQE branding and color scheme
- Dynamic QR code generation for easy access
- Responsive design with embedded resources
- Custom fonts and styling

## Project Structure

- `presentation.qmd` - Main presentation content in Quarto markdown
- `custom_theme.scss` - Custom styling and LoQE brand colors
- `_quarto.yml` - Quarto project configuration
- `R/` - R scripts for configuration and rendering
- `Materials/` - Images, logos, and generated QR codes

## Quick Access

🖥️ **Live Presentation**: [https://ondrejmottl.github.io/Presentation-FlashTalk-JF-20250926/](https://ondrejmottl.github.io/Presentation-FlashTalk-JF-20250926/)

😸 **Source Code**: [https://github.com/OndrejMottl/Presentation-FlashTalk-JF-20250926](https://github.com/OndrejMottl/Presentation-FlashTalk-JF-20250926)

## Setup

### Prerequisites

To work with this presentation, you need:

1. **Quarto** - Follow installation instructions at [quarto.org](https://quarto.org/docs/getting-started/installation.html)
2. **R** (optional) - For running R scripts and generating QR codes
3. **Git** - For version control

### Local Development

1. Clone this repository:
```bash
git clone https://github.com/OndrejMottl/Presentation-FlashTalk-JF-20250926.git
cd Presentation-FlashTalk-JF-20250926
```

2. Install R dependencies (if using R features):
```r
renv::restore()
```

## Usage

### Rendering the Presentation

The presentation can be rendered using:

1. **VS Code/RStudio** (recommended): Use the Quarto extension and render button
2. **Command line**:
```bash
quarto render
```

The rendered presentation will be saved as `index.html`.

### Customization

- **Content**: Edit `presentation.qmd` to modify slides
- **Styling**: Adjust colors and fonts in `custom_theme.scss`
- **Configuration**: Modify settings in `_quarto.yml`

## Features

- **Dynamic QR Codes**: Automatically generated QR codes for easy sharing
- **LoQE Branding**: Custom color palette and Laboratory of Quantitative Ecology styling
- **Responsive Design**: Works on desktop and mobile devices
- **Self-contained**: All resources embedded for offline viewing

## Laboratory of Quantitative Ecology

This presentation represents work from the Laboratory of Quantitative Ecology at Charles University.

**Contact**: Ondřej Mottl  
📧 Ondrej.mottl@gmail.com  
🌐 [Laboratory Website](https://ondrejmottl.github.io/lab/about_the_lab.html)  
🐱 [GitHub](https://github.com/OndrejMottl)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

*Built with ❤️ using Quarto and Reveal.js*

## Publishing

Once rendered, the presentation can be published on GitHub Pages. Go to repo Settings of the repository and set the Pages source `Deploy from a branch`. The webpage will render on every commit and will be available at `https://<username>.github.io/<repo_name>/`.
