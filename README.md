# Crea tu personaje

Create, draw and describe a character in Spanish, then print it as a character sheet.

Crea tu personaje is a free browser game for adult and teenage learners of Spanish (levels A1 to B2). Players pick an interest, choose their character's looks and personality from dropdown menus, watch the drawing change, and then describe the character in Spanish with short fill-in exercises. At the end they can print a character sheet in the style of a role-playing game.

The game uses European (Spain) Spanish.

> **Disclaimer:** Crea tu personaje is a hobby project, built and maintained in spare time, not a commercial product or an official course. Support is welcome and goes towards its further development: see [Support](#support).

## How to play

1. Press **Crear nuevo personaje**, then choose an interest, a made-up name and a gender for the character. The character does not have to be like the player, and players should not use their real names.
2. Press **¿Cómo es? (Nivel A1)** and make choices from the dropdown menus.
3. Press **Ver características** to see the drawing and the description.
4. Fill in the short exercises: choose the missing verb in each sentence, then press **Comprobar**.
5. Press **Añadir más características** to move on to the next level. The button unlocks at 7 correct answers out of 10, or straight away when the exercises are off.
6. Press **Generar ficha de personaje** at any level to open a printable character sheet. At the end of B2 the game congratulates the player and offers the sheet and a mini certificate.

## Levels

| Level | What the player adds |
| --- | --- |
| A1 | Basic description: name, age, height, hair, eyes, glasses, personality, home, likes, role, own object |
| A2 | Clothes, beard, bag and its contents, companion, abilities, strengths and weaknesses, six dice-rolled stats, special traits |
| B1 | Personality, wishes, childhood (past tense), goals, future, advice |
| B2 | Free time and decisions (conditional), dreamed power, attitude, changes, principles, regrets, secrets |

Every level builds on the previous one, and the copied description always contains everything chosen so far.

## Interests

Six themes change the colours, the level pictures and the available options: exchange student, sport, animals, fantasy, mystery and music. The page header always shows the welcome picture.

## Options

The welcome page has three quick switches, **Show English translations**, **Screen reader friendly version** and **Show grammar exercises** (on by default), and two sections that open on demand: **How it works** and **For teachers / Para profesores**, which explains the two modes.

The gear button on the right opens the options:

1. **Practice mode** or **Test mode**. Practice mode is the default. In practice mode every option below can be changed freely, and the best result of the exercises counts. In test mode the exercises are always on, the English translations and the solutions are always off, and the result of the first check counts; the player can still correct the answers and move on. The mode is chosen before the character is started and stays fixed for that character; to change it, use **Crear nuevo personaje**.
2. **Show English translations** shows English help next to the Spanish text. The English follows the character's gender (he, she, they).
3. **Screen reader friendly version** turns every dropdown menu into radio buttons. It is available in both modes and is off by default.
4. **Show grammar exercises** shows or hides the fill-in exercises.
5. **Show answers** (only with the exercises on) shows a solutions button in each exercise.
6. **Change the features of level …** goes back to the choices of the current level.
7. **Create a new character** deletes the saved character and starts again, after a confirmation question. The settings are kept.

The game content is in Spanish. The welcome page, the options, the instructions, the error messages and the hints for screen readers are always in English, because the game is for people who are still learning Spanish.

## Character sheet and mini certificate

The character sheet shows the picture of the highest level reached, the drawing and only the information filled in so far, plus the grammar score when the exercises were on. It is laid out for A4 portrait.

The mini certificate (titled *Diploma de Crea tu personaje*) appears at the end of B2 when the exercises were on for at least one level. It shows the grammar score by level, the mode and the date. The player can type a name on it before printing; this name is not saved.

Use **Ctrl+P** (**Cmd+P** on Mac) if the print dialog does not open by itself.

## Accessibility

The game is built to meet WCAG 2.2 level AA, using native HTML elements first and ARIA only where needed. Everything can be used with a keyboard, text can be enlarged to 200 percent, the layout reflows down to 320 pixels wide, state is never shown by colour alone, and animation is turned off when the system asks for reduced motion. Each exercise gap is announced together with its full sentence.

Every passage is marked with its own language: the welcome page, the skip links and the English hints are marked as English, and the game text is marked as Spanish, so that screen readers can switch pronunciation. English translations stand next to buttons, field labels and radio buttons, not inside them, because some screen readers read a whole control in one language. The character drawing has a text description with English labels and Spanish values. Decorative header pictures are hidden from screen readers.

### Screen reader friendly version

Some screen readers, including VoiceOver, may read the options of a dropdown menu with the voice of the device, even when the options are marked as Spanish. The **Screen reader friendly version** switch, on the welcome page and in the options, shows the same choices as native radio buttons, which are read in Spanish. This version also shows the results of the dice and the trait cards without animation. The title of every group of choices is a heading, so screen reader users can move between groups with their heading commands. The game works the same way in both versions, and the switch can be changed at any time without losing any choices.

### Known limitation

The name field on the mini certificate has browser autofill switched off (`autocomplete="off"`). WCAG 2.2 success criterion 1.3.5 (Identify Input Purpose) asks for autofill support on fields that collect information about the user. The game is also used by minors, and autofill would offer the stored real name of whoever uses the device, so it stays off on purpose to protect players' privacy.

## Feedback

The footer of every game screen links to a short [feedback form](https://forms.gle/oRGDwkkB1UzPSuM49) in English and Hungarian. It opens in a new tab, so the game stays where it was. The form runs on Google Forms, outside the game. The link is not on the printed sheet or mini certificate.

## Support

The game is a hobby project, made pro bono and free to use. Support helps fund its further development, such as new themes, levels and fixes. Anyone who finds it useful can contribute on [Buy Me a Coffee](https://buymeacoffee.com/inkluziweb). The link appears on the welcome page and, in Practice mode only, below the final screen. It never appears in Test mode, which is meant for class use, or on the printed sheet or mini certificate.

## Privacy

The game is a single HTML file, pictures included. Progress is kept only in the browser's local storage on the player's own device.

When the game runs on its public website, it counts visits and a few anonymous events (a new character started, a game started in Test mode, a level unlocked or opened, a character sheet or a mini certificate opened, the English translations or the screen reader friendly version switched on or off, the support or feedback link clicked) with GoatCounter. GoatCounter uses no cookies and stores no personal data. Names typed into the game are never sent anywhere. Inside other hosts, such as a Claude artifact, nothing is counted.

## Testing

A manual tester worksheet covering basic function, accessibility and content checks is available for people who test the game without technical training.

## License

Copyright (c) 2026 Andrea Fejes. All rights reserved. The game may not be used or reused for commercial purposes, and no part of it may be copied, modified or redistributed without the owner's written permission. See the `LICENSE` file for the full terms.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: page, styles, scripts, all text and the header pictures |
| `README.md` | This file |
| `LICENSE` | Terms of use |
