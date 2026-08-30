# Dracula + LYT
<img src="https://github.com/xRyul/ObsidianMD_LYT_Dracula_Theme/blob/main/Overview.jpg" width="1500">

Theme for Obsidian MD.

A mix of LYT Mode (https://github.com/nickmilo/LYT-Mode) and Dracula (https://github.com/dracula/obsidian).
- LYT Mode originally comissioned by nickmilo (https://github.com/nickmilo/) & designed by ceciliamay (https://github.com/ceciliamay)
- Dracula Theme project created by Zeno Rocha (https://github.com/zenorocha/)

## Key features:
+ Dracula inspired Syntax Highlighting 
<img src="https://github.com/xRyul/ObsidianMD_LYT_Dracula_Theme/blob/main/Images/Code_Highlighting_SourceMode.jpg" width="720">
+ Dracula inspired Blog Style Headings
<img src="https://github.com/xRyul/ObsidianMD_LYT_Dracula_Theme/blob/main/Images/Heading.jpg" width="506">

## How to install
1. Download obsidian.css file from Github repo. Feel free to rename it to somethig what you can recognise later e.g. LYTDracula.css
2. Drop LYTDracula.css into `~/vault/.obsidian/snippets/`
3. Open Obsidian
4. Switch to Default Obsidian Theme. Settings > Appearance > Themes > Manage > activate the Default theme.
5. Select Dark Mode. Settings > Appearance > Base theme: Dark. Or <kbd>CMD+P</kbd> , type "dark" then <kbd>ENTER</kbd>.
6. Activate the snippet. Settings > Appearance > enable the toggle "LYTDracula"

## Changing heading sizes

To change the size of H1-H6 headings, edit the CSS variables `--h1-size` through `--h6-size` in the `:root` block of `obsidian.css` (or your renamed snippet). Set them all to the same value for a uniform medium size, for example:

    :root {
        --h1-size: var(--font-text-size);
        --h2-size: var(--font-text-size);
        --h3-size: var(--font-text-size);
        --h4-size: var(--font-text-size);
        --h5-size: var(--font-text-size);
        --h6-size: var(--font-text-size);
    }

Save the snippet and refresh Obsidian.
