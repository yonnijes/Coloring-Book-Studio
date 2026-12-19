Coloring Book Studio

Create custom coloring books with OpenCode.

Coloring Book Studio is an OpenCode skill that transforms ideas, stories, characters, and themes into printable coloring books.

It automates the entire creation workflow: content planning, illustration generation, visual consistency, image processing, quality validation, and PDF export.

Features

* Natural language input: Describe the coloring book you want to create.
* Content planning: Organize pages, themes, stories, and characters.
* AI image generation: Use OpenCode’s native generate_image tool when available.
* SVG fallback: Generate vector illustrations programmatically when image generation is unavailable.
* Visual consistency: Maintain character appearance and artistic direction across pages.
* Image processing: Normalize contrast, clean backgrounds, and prepare illustrations.
* Quality validation: Check illustrations before including them in the final book.
* Print-ready export: Generate individual PNG pages and a combined PDF.

How it works

Coloring Book Studio uses a hybrid illustration engine.

User prompt
    |
    v
Book planning
    |
    v
Art direction
    |
    v
Illustration generation
    |
    +---- OpenCode generate_image
    |
    +---- SVG generation (fallback)
    |
    v
Image processing
    |
    v
Quality validation
    |
    v
PNG pages + PDF

The same OpenCode agent coordinates the entire process. Image generation may use a separate image model depending on the available provider and configuration.

No external image-generation API is mandatory.

Requirements

* OpenCode
* Python 3.10+
* A connected image-generation provider in OpenCode for native image generation (optional).
* Python dependencies listed in requirements.txt.

Installation

1. Clone the repository

git clone https://github.com/YOUR_USERNAME/coloring-book-studio.git
cd coloring-book-studio

2. Install Python dependencies

python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

3. Install the OpenCode skill

Copy the skill into your OpenCode project:

.opencode/
└── skills/
    └── coloring-book/
        ├── SKILL.md
        ├── references/
        └── scripts/

Alternatively, clone or copy this repository’s skill directory into your project’s .opencode/skills/ directory.

4. Configure image generation (optional)

OpenCode’s native image generation is experimental and requires a compatible connected provider.

You can allow OpenCode to select an available image model automatically by adding this to your opencode.jsonc:

{
  "$schema": "https://opencode.ai/config.json",
  "experimental": {
    "image_generate": {}
  }
}

If image generation is unavailable, the skill can use its SVG fallback.

Usage

Start OpenCode and ask it to create a coloring book.

Examples:

Simple coloring book

Create a 10-page coloring book about dinosaurs
for children aged 5 to 8.
Use simple cartoon illustrations.
Export it as A4 PDF.

Biblical coloring book

Create a 12-page coloring book based on
stories from the Old Testament.
Target audience: children aged 4 to 7.
Language: Spanish.
Style: cute cartoon illustrations.
Include a cover and a printable PDF.

Custom story

Create a coloring book about a little fox
who explores an enchanted forest.
Use the same character design throughout
all pages and create a sequential story.

Output

Each generated book is stored in its own directory.

books/
└── dinosaur-adventures/
    ├── book.json
    ├── planning/
    │   ├── outline.md
    │   ├── character-bible.md
    │   └── art-direction.md
    ├── pages/
    │   ├── page-001.png
    │   ├── page-002.png
    │   └── page-003.png
    ├── source/
    ├── output/
    │   ├── coloring-book.pdf
    │   └── preview.png
    └── quality-report.md

Print specifications

Default output settings:

Specification	Default
Image format	PNG
Document format	PDF
Resolution	300 DPI
Page size	A4
Orientation	Portrait
Background	White
Illustration	Black outlines
Shadows	Disabled
Gradients	Disabled

The page size, orientation, complexity, and other settings can be customized for each book.

Project structure

coloring-book-studio/
├── SPEC.md
├── README.md
├── LICENSE
├── requirements.txt
├── opencode.jsonc
├── books/
└── .opencode/
    └── skills/
        └── coloring-book/
            ├── SKILL.md
            ├── references/
            │   ├── art-direction.md
            │   ├── character-consistency.md
            │   ├── prompt-template.md
            │   ├── print-specifications.md
            │   └── quality-checklist.md
            └── scripts/
                ├── process_image.py
                ├── render_book.py
                └── validate_book.py

Development roadmap

* [x]	Define project specification.
* [ ]	Implement the OpenCode skill.
* [ ]	Integrate native image generation.
* [ ]	Implement SVG fallback.
* [ ]	Implement PNG processing.
* [ ]	Implement PDF generation.
* [ ]	Add technical quality validation.
* [ ]	Improve character consistency.
* [ ]	Add visual quality checks.
* [ ]	Add covers and advanced book layouts.

Limitations

* Native image generation depends on the tools and providers available in OpenCode.
* SVG fallback illustrations are programmatically generated and may have less visual complexity than AI-generated illustrations.
* Visual validation may require manual review.
* OpenCode’s native image-generation functionality is experimental and may change.

License

This project is licensed under the MIT License.

Contributing

Contributions, suggestions, and improvements are welcome.

Please open an issue to discuss significant changes before submitting a pull request.

⸻

Coloring Book Studio — From imagination to printable coloring books.