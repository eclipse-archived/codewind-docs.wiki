# Images guidelines
Add images to Codewind documentation.

## Where do I place images?
- If you want to add images to the documentation, save them in the [docs/images](https://github.com/eclipse/codewind-docs/tree/master/docs/images) folder.
- If you are adding many images to the same `.md` file or documentation section, consider creating a subfolder, such as how `images/che-docs` stores images that appear in the Codewind Che documentation.

## How do I format my images in Markdown?
- Format: `![<image-description>](images/<subfolder>/<image-name>.<file-type>){:width="<number-of-pixels-wide>"}`
- Example: `![Creating a Codewind project with IntelliJ](images/imagesfornews/intelliJ-techpreview.gif){:width="800"}`

## How can I make sure my images are good quality?
- Remember to crop out personal or confidential info, such as names or a bookmarks bar on a web browser, in your images.
- If cropping isn't an option, you might need to blur info out instead.
- If your image is white or has a white background, it will blend into the documentation page that it's on. To separate the image from the page, add a 1px black border around it.
- If you aren't sure how to blur part of an image or add the border, or if you don't have the software to do so, [open an issue](https://github.com/eclipse/codewind/issues/new/choose) so the Codewind team can help.