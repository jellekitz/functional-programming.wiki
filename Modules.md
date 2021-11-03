**Modules** zijn aparte files waarin je één of meerdere functies inzet zodat de code mooi overzichtelijk blijft. Vroeger was het zo dat je vrij kleine stukjes JavaScript nodig had voor een website en alles in principe in één file kon zetten. Tegenwoordig worden er allerlei applicaties gemaakt met JavaScript en dan kan het zo zijn dat je nogal veel JavaScript regels in je project heb zitten. Het is dus een good practice om je code te verdelen in meerdere **module**s.

## Export

Er zijn twee soorten exports, named exports en default exports.

### Named exports

Named exports kunnen meerdere exports of een enkele per module zijn.

<img src="https://user-images.githubusercontent.com/15923433/140082542-0e116b51-090e-4a60-a3a4-c86e0ee85d21.png" alt="named export" width="500" />

### Default exports

Een default export kan maar één keer per module. Het handige aan een default export is dat je hem kan importeren als hoe jij hem wilt hebben op dat moment.

## Imports

Ook bij een import zijn er meerdere mogelijkheden. Zo kan je een hele module importen of delen daar van.

### Import an entire module's contents

<img src="https://user-images.githubusercontent.com/15923433/140083689-474e62e2-139a-4865-975e-05c273179d9d.png" alt="import all" width="500" />

### Import a single export from a module

<img src="https://user-images.githubusercontent.com/15923433/140084205-0741572f-a695-4c2b-9723-8b6fde4998c0.png" alt="single" width="500" />

### Import multiple exports from module

<img src="https://user-images.githubusercontent.com/15923433/140084323-d018ad95-29f6-4dab-b389-098f393927a9.png" alt="multiple" width="500" />

## Bronnen

* [export - JavaScript | MDN. (2021, 13 september). Developer.Mozilla. Geraadpleegd op 3 november 2021, van](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)
* [import - JavaScript | MDN. (2021, 8 augustus). Developer.Mozilla. Geraadpleegd op 3 november 2021, van](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)