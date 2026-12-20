# Academic website — Quarto source migration (V21)

Edit the .qmd pages in a text editor, RStudio or VS Code. Most content is plain Markdown. The academic content is migrated from V21 HTML; Quarto uses its own multi-page navigation and styles, not the exact V21 design.

Install Quarto, then from this folder:

    quarto preview
    quarto render

The rendered website is placed in docs/. For GitHub Pages, configure the publishing branch and /docs folder, or set up Quarto's GitHub Pages workflow. The Quarto application is not installed in the current environment, so confirm preview, navigation, external links, generated assets and privacy behaviour locally before publishing. No analytics, external embeds or search service have been configured. The HTML V21 package is the ready-to-open alternative.
