Keep Codewind documentation consistent with correct grammar and proper formatting. These style guidelines apply to Codewind documentation, including guides and tutorials.

# Accessibility
- To test content for accessibility, use the [Dynamic Assessment Plugin (DAP) tool](https://www.ibm.com/able/dynamic-assessment-plug-in.html) in Google Chrome.
- Add alt text to screenshots for readers who use screen readers. For information on formatting images, see [Images guidelines](https://github.com/eclipse/codewind-docs/wiki/Images-guidelines).
- Avoid sight-related words when writing instructions.
  - Avoid directional words when referring to the UI, such as "Click the button below."
  - Avoid mentioning colors, such as "Click the blue button."

## Acronymns
## Notes
## Arrows

# Heading and titles
- Use sentence case. Capitalize only the first word and proper nouns in titles and headings.
- Begin titles and headings with a gerund, such as "Installing" or "Creating."
- Avoid the ambiguous word "using" in a title or heading. "Using" can refer to many different tasks.
- Headings are formatted based on basic Markdown: https://www.markdownguide.org/basic-syntax/
  - Use `#` for titles like the name of the page.
  - Use `##` for subheadings.
  - Use `###` for further subdivision.
  - Try to avoid `####` and any smaller heading.

# Body text formatting

## Adding notes
- Follow this format when creating a note: `**Note:**`
  - Make it bold.
  - Include the colon inside the bold formatting.
  - Capitalize the first word after the word "Note."
  - Example: "**Note:** Install the latest version of Codewind."
- Other notations like **Important:**, **Optional:**, and **Caution:** should be formatted like **Note:**.
  - Use **Caution:** to alert the user to proceed with caution and explain why the user should exercise caution. See [Error appears after installing or updating Codewind](https://www.eclipse.org/codewind/troubleshooting.html#error-appears-after-installing-or-updating-codewind) for an example of a **Caution** note.
  - We shouldn't need to use **Warning:**. It implies a greater level of danger.

## Arrows
- Use arrows when indicating navigation menu items.
  - Example: `Click **Documents**>**GitHub**>**codewind-docs**.`
- Do not use arrows for lists of actions. Use commas like you would in any other list.
  - Example: "Enter your changes, save your file, and open a new window."

## Bold
- Use **bold** for button names, UI elements.
- Don't include punctuation as part of bolded words unless the punctuation is part of the name.
  - Example: If a button is named **Open File**, don't make any surrounding punctuation bold because the punctuation is not part of the button name.
- The project name "Codewind" should not be bold unless referring to a UI element.

## Code phrase format
- Use `code phrase format` for text, commands, or lines of code that the user needs to enter.
- Also use `code phrase format` for file names and file paths.
- Don't include punctuation inside of `code phrase formatting` unless the punctuation mark is part of the code itself.
  - Users want to quickly and easy distinguish code from surrounding text so they can copy and paste it into their command lines.
  - Extra punctuation marks can make code unusable.
  - Example 1: "To commit your changes in GitHub, enter `git commit -s -m "note on changes"`."
  - Example 2: "To commit your changes in GitHub, enter the `git commit -s -m "note on changes"` command."

# Images
- Don't break a sentence with a big screenshot. Use shorter sentences to precede a screenshot instead of a longer sentence that spans multiple screenshots.
- For information on formatting images, see [Images guidelines](https://github.com/eclipse/codewind-docs/wiki/Images-guidelines).

## Linking
- Use linked text instead of a URL.
- When linking a file, use its title as the hyperlink.
- Examples:
  - ✅"For more information, see [Installing Codewind for Eclipse](https://www.eclipse.org/codewind/mdt-eclipse-installinfo.html)."
  - 🚫"For more information, see https://www.eclipse.org/codewind/mdt-eclipse-installinfo.html."

## Lists
- Use unordered, bulleted lists for items of equal importance and for items that do not need to be performed in a specific order.
  - Unordered lists are probably good for listing projects or team member names.
  - List the items in alphabetical order.
  - Make unordered lists parallel if possible. For example, make all items in the list complete sentences or make all items a noun + a prepositional phrase.
- Use numbered, ordered lists for items that require a specific order, such as instructions. 

## Other body formatting
- Avoid using italics for emphasis because of the similarity of italics with surrounding "normal" text.

## Mood
## Parenthesis
## Pronouns
## Punctuation
## Spelling
## Style
## Verb tenses


