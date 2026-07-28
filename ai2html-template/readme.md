# NBC Local AI2HTML Guide

AI2HTML is an open-source script for Adobe Illustrator that converts Illustrator documents into responsive HTML and CSS. Originally developed by The New York Times, it's an invaluable tool for creating precise and accessible web graphics. This guide outlines the steps and best practices for using AI2HTML in your projects.

## Step by Step Process

To get started with AI2HTML, follow these steps:

1. Download the `ai2html.js` script from the official [ai2html website](http://ai2html.org/).
2. Move the script to your Illustrator scripts directory, which is typically found in `Applications > Adobe Illustrator > Presets > [Language] > Scripts`.
3. To create a new AI2HTML graphic, copy the template folder from the repository into your working directory.
4. Open the Illustrator template file provided within the template folder.
5. Design your graphic within Illustrator, ensuring to remove any unused artboards.
6. Run the AI2HTML script by navigating to `File > Scripts > Other Script...` and selecting `ai2html.js`.
7. After running the script, check the generated `output` folder for PNGs and an HTML files. There are two HTML files, `project-name.html` and `project-name.preview.html`. The first file will hold just your graphic, the second will have pym and your hed, dek, etc. if you included them (see below).
8. Make sure the graphic is responsive and looks good on different screen sizes.
9. For any changes, rerun the script in Illustrator which will regenerate the necessary files.

## HTML Template + Adding Hed/Dek
Your file is automatically set to use `template.html` as a template, which has `pym.js` built in. 

If you want to generate a graphic with a hed, dek and source note in our style, you can set `local_preview_template` to `template-with-hed.html` under `ai2html-settings` in your Illustrator file. Add your hed, dek, source and byline with the variables under `ai2html-settings`.

If you don't want to include all elements, like a dek, for instance, go into `template-with-hed.html` and delete the corresponding html element. Rerun the `ai2html.js` script in Illustrator.

You can also use your own custom template if you'd like. Templating inspired by [this repo](https://github.com/eidietrich/pym-ai2html-template) from the Montana Free Press.

## FAQ

**How does it work?**

AI2HTML converts text into HTML and uses background images to maintain the integrity of the Illustrator file's design.

**What viewport sizes are available in the template?**

The AI template offers four sizes: desktop (737px), tablet (665px), mobile (350px), and full-width/feature (1,100px).

**What fonts are included in the template?**

The template includes Arthouse Regular, Medium, and Bold. Fonts can be added or changed in the `ai2html-config.json` file located in the assets folder.

**I’m new to this. Where should I start?**

There are several approaches:

- Create a base graphic in another platform and refine it in Illustrator.
- Add spot illustrations or photos and annotate them for different viewports.
- Utilize tools like figma2html for a workflow centered around Figma.

## Ideas for Future Features

- Automatic addition of credit/source line.
- Incorporation of additional fonts.

For more details and examples, visit the official [ai2html project](http://ai2html.org/).
