# Lighthouse Accessibility Test
<img width="717" height="328" alt="image" src="https://github.com/user-attachments/assets/b50043c8-2d9f-4a16-90b8-84f2ab07a8a1" />

Op het moment dat ik dit typ is de score 70/100. De score is vooral erg laag vanwege het contrast in de kleuren. Ik heb dit overgenomen van hun bestaande website dus ik wil dit liever zo laten, aangezien het hun keuze is.

## Names and labels
<img width="518" height="307" alt="image" src="https://github.com/user-attachments/assets/9e50ed45-511f-4f24-bbb5-d945d615afe5" />

Er is geen label voor het input element, dus dat is slecht voor screen readers. Deze ga ik later nog toevoegen.

## Contrast
<img width="499" height="477" alt="image" src="https://github.com/user-attachments/assets/a5afc4c4-7dee-4ff3-ba8b-49f4a7078fb9" />

Zoals ik al eerder zei is het contrast niet al te best, vooral dankzij de buttons die een kleine uitlijn hebben met een licht oranje kleur. De oranje kleur op een witte achtergrond werkt niet heel goed samen.

## Tables and lists
<img width="507" height="468" alt="image" src="https://github.com/user-attachments/assets/f5fbce87-c386-49df-a1ef-b06920dd71e4" />

Er zitten meer elementen in de unordered lists dan wat moet. Eigenlijk moeten er alleen maar **li** elementen in **ul** komen, maar er zitten ook fotos in de header, en p in de footer voor de categorieën.

## Manual checks
- Interactive controls are keyboard focusable

      Tabben werkt goed op de website, alle klikbare elementen worden gehighlight.

- Interactive elements indicate their purpose and state
<img width="305" height="289" alt="image" src="https://github.com/user-attachments/assets/28a2b341-d53f-4d0f-97f9-e8303f35cc64" />

      De buttons veranderen van kleur in de binnenkant en worden een beetje groter als je met je muis over het element hovered.

- The page has a logical tab order

      De order werkt goed, alleen op telefoon in de uitklapbare sidebar worden de elementen voorgelezen terwijl hij niet is uitgeklapt.

- Visual order on the page follows DOM order

      Ja, de site content komt overeen met hoe het staat in de HTML.

- User focus is not accidentally trapped in a region

      Dit gebeurt niet.

- HTML5 landmark elements are used to improve navigation

      Landmark elements zijn gebruikt ja. De header staat in een `<header>` tag, de content staat in een `<main>` tag, en de footer staat in een `<footer>` tag.

- Offscreen content is hidden from assistive technology

      De enige offscreen content is de sidebar, die `display: none` heeft op desktop.

- Custom controls have associated labels

      De textareas hebben aria-labels.

- Custom controls have ARIA roles

      Nee, ik gebruik geen ARIA roles.

# WCAG Audit

## Keyboard Test
- Make sure there is a visible focus style for interactive elements that are navigated to via keyboard input.
      
<img width="297" height="33" alt="image" src="https://github.com/user-attachments/assets/9998e24b-ff08-4832-90aa-717fc9e71bd0" />

<img width="350" height="160" alt="image" src="https://github.com/user-attachments/assets/08966aa8-9f90-46e4-8c04-18ec8d19c396" />

      Dit werkt goed, alle elementen worden goed gehighlight.

- Check to see that keyboard focus order matches the visual layout.

      De order is goed, de focus gaat de goede kant op op de website. Bijvoorbeeld in de header gaat hij alle links af van boven naar beneden, daarna gaat hij door naar de login en signup knop, daarna alles in de main content.

- Remove invisible focusable elements.
      Op telefoon is de sidebar nog focusable offscreen dus die moet op `display: none` gezet worden aan het eind van de animatie waar hij terug gaat.

## Screenreader Test
      Alle tekst word goed voorgelezen.

https://github.com/user-attachments/assets/e29be6c5-d227-4f91-9a5d-8db45b9b4ecd

## Interactive Elements Test

Alle klikbare elementen op de website hebben een hover effect en/of animatie, dan kan je zien dat je er op kan klikken. Ook word de cursor een pointer, dat geeft ook aan dat je er op kan klikken.

## Headings and Landmarks Test

Er zit maar 1 heading in, en dat is de titel (Test for yourself: ASCII to sheet music). Die gebruikt h1, de rest van de tekst op de website zijn a en p.

<img width="427" height="250" alt="image" src="https://github.com/user-attachments/assets/920fb9a1-7fd9-465e-b115-7d950e5c5b57" />
