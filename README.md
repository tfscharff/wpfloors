# Floor Maps

A WordPress plugin that shows accessible floor maps of a library or any building. Staff upload an
SVG map for each floor and add every label (rooms, services, collections, restrooms, elevators,
entrances, exits, emergency rescue areas and kits) in wp-admin, without touching code.

- **wp-admin → Floor Maps → Floors**: add, rename, reorder and delete floors, and choose each
  floor's SVG map from the Media Library.
- **wp-admin → Floor Maps → Labels**: choose a floor, then click the map to add a label. Edit, move
  or delete labels from the table under the map.
- **`[floor_maps]`**: put this shortcode on a page to show every floor. Each floor shows the map
  with its labels, followed by the same information as a text list.

Color never carries meaning. Each type of label has its own icon (offices and collections can show up to 5 characters instead),
and every label
also appears in the text list.

## Status

2.25.1 is the current release. A fresh install has no floors and no maps.

## Your SVG maps

- **SVG only.** Upload a `.svg` file for each floor. The plugin doesn't take other formats and
  doesn't convert anything. It lets editors upload SVGs, which WordPress normally blocks.
- **No words on the map.** Add every name as a label instead, so it appears in the text list that
  screen reader users rely on.
- **Dark walls on a light background,** at least 3:1 contrast.
- The SVG needs a `viewBox` (or a width and height), which normal exports from Illustrator,
  Inkscape or CAD tools include.
- For security, uploads are refused if the SVG contains scripts, event handlers, entity
  declarations, links to other files or pages, or CSS that loads other files. If an upload is
  refused, export the drawing again as a plain SVG.

## Notes for staff

- Nothing changes on the website until you click **Save**.
- **Show name on the map:** each label has this checkbox. It's on by default for rooms, services,
  quiet study areas, studios, collections, offices and entrances, and off for printers, checkouts,
  computers, vending machines, restrooms,
  elevators, emergency exits, rescue areas and kits, whose symbol says what they are. Turn
  it off wherever names would overlap. Every name is always in the list under the map.
- Deleting a floor deletes its labels when you click Save. Reload the page before saving to undo.
- To place a label without a mouse, use **Add a label by typing its position** (or **Edit**) and type the position in
  **Across** and **Down** (percent of the map from the left and from the top).
- After saving, purge your site's page cache if the public page doesn't show your change yet.
- **Open full-size map** shows one floor on its own page (`/?wpfloors_map=<floor>`).
- **Accessibility scanners** (axe, wpa11y) list every map label as a color-contrast warning that
  "needs review". They can't measure text drawn over a map image. The labels pass: each one is black
  on its own white outline (21:1), and the list under the map has the same text. Check the map by
  eye, then dismiss the warnings. Each marker has a fixed id (`wpfloors-<floor>_<label id>`), so a
  dismissal stays put when other labels change. A new or deleted-and-re-added label needs
  dismissing once.

## Development

Plain PHP and vanilla JS, no build step. Run the tests (stubbed WordPress functions) with:

```
php -l wpfloors.php
php tests/run.php            # add a folder path to also write preview HTML pages there
```

## Credits

Marker icons are from [Font Awesome Free](https://fontawesome.com) 6.7.2 (solid style), licensed
[CC BY 4.0](https://fontawesome.com/license/free). Copyright 2024 Fonticons, Inc.

## Install

Download the zip from the latest GitHub release. In wp-admin, go to Plugins → Add New → Upload
Plugin, choose the zip, then choose **Replace current** if it's already installed.

## Changelog

### 2.25.1 (2026-11-30)

- The plugin's author is now listed as Thomas Scharff. No change to how the plugin works.

### 2.25.0 (2026-10-28)

- Each map marker has a fixed id, `wpfloors-<floor>_<label id>`, which survives renames, moves and
  reordering. Accessibility scanners build their selectors from it, so dismissed axe "needs review"
  contrast warnings for map labels stay dismissed when other labels change. Nothing looks different.
- README explains why scanners flag map labels for review and why they pass.

### 2.24.0 (2026-10-20)

- New **Quiet study** label type: Font Awesome's muted speaker (volume-xmark) icon, listed under
  "Rooms and services", with its name on the map by default.
- New **Vending machines** label type: Font Awesome's cookie-bite icon, listed under "Rooms and
  services", symbol only on the map by default.
- **Studio** uses Font Awesome's microphone in place of the headphones.

### 2.23.0 (2026-10-14)

- **Office** has an icon now: Font Awesome's hashtag. It's Office's symbol in the key, and an office
  with no number shows it on the map and in the list (in place of a typed "#"). Offices with a
  number still show their number.

### 2.22.0 (2026-10-14)

- Map image URLs now end in `?v=` plus the file's last-modified time, so a map SVG replaced under
  the same file name (for example over SFTP) shows up right away instead of staying cached for a
  year. This applies to the public maps, the full-size map page and the editor.

### 2.21.0 (2026-10-14)

- Office and collection characters are always the same size as the names, instead of shrinking to
  an icon's width. On the map, a name beside long characters moves out to clear them. In the list
  they're plain bold text, the same size as the name.

### 2.20.0 (2026-10-14)

- **Show icon on the map:** each label can hide its icon (or an office's or collection's
  characters) on the map, the same way it can hide its name. It's on by default. With the icon
  off, the name is centered on the spot. The list under the map always shows the icon, and the key
  lists only the icons shown on that map. The labels table's "On the map" column says what shows.
- In the editor, a label with both its icon and name turned off still shows a faint icon so you can
  find it; the public map shows nothing for it.

### 2.19.0 (2026-10-14)

- Icons are smaller: 1.5 times the height of the name text (was 1.75). Names and office and
  collection characters are spaced to match.

### 2.18.0 (2026-10-14)

- Every icon on the map is now the same height, 1.75 times the height of the name text, so all
  icons are a little smaller (restroom and elevator no longer have their own size). Names sit a
  little closer to their icons, and office and collection characters fit within about an icon's
  width.

### 2.17.0 (2026-10-14)

- **Name position:** each label can put its name on the map to the right, left, top or bottom of
  its icon. Labels saved before 2.17.0 keep their placement (left near the right edge, otherwise
  right), and new labels start the same way. The labels table shows each name's position.

### 2.16.0 (2026-10-14)

- **Restroom** uses Font Awesome's gender-neutral toilet icon in place of the man and woman.
- The restroom and elevator icons are 10% smaller.

### 2.15.0 (2026-10-14)

- Office numbers and collection characters can include hyphens, e.g. "ND-NK" (still up to 5
  characters).

### 2.14.0 (2026-10-14)

- **Collections** can show up to 5 letters and digits, e.g. a call number range like "ND", in place
  of the book icon, the same way offices show their number. Choose Collection as the type and fill
  in **Characters**. A collection with none keeps the book icon. Screen readers hear them in the
  list ("Collection ND").

### 2.13.0 (2026-10-14)

- Markers no longer have shapes around them: each label is just its icon, or for an office its
  number, in black with a thin white outline so it stays readable over walls. Icons are a little
  larger. An office with no number shows "#", which is also its symbol in the key.

### 2.12.0 (2026-10-14)

- New **Office** label type: a folder-shaped marker with the office's number inside it, in place of
  an icon. Choose Office as the type and an **Office number** field appears (up to 5 letters and
  digits, e.g. "214" or "2M201"). Longer numbers shrink to fit. Listed under "Rooms and services",
  name shown on the map by default; screen readers hear the number in the list ("Office 214").

### 2.11.0 (2026-10-14)

- Removed the **Stairs** label type. Any stairs labels no longer show, and are deleted the next
  time the floor is saved.
- "Restrooms, elevators, stairs and entrances" is now "Restrooms, elevators and entrances".

### 2.10.1 (2026-10-14)

- The lists under each map no longer spell out the type in each row ("Stairs: East stairs"). Each
  row is its icon and name; the key spells out the types. Screen readers still hear the type, since
  they skip the icons.

### 2.10.0 (2026-10-14)

- New **Computers** label type: Font Awesome computer icon in a house-shaped marker, listed under
  "Rooms and services", symbol only on the map by default.

### 2.9.0 (2026-10-14)

- **Exit** is now **Entrance and exit**, for everyday doors. Same icon and shape; it's listed under
  "Restrooms, elevators, stairs and entrances" (renamed from "Restrooms, elevators and stairs") and
  shows its name on the map by default. Labels saved before 2.9.0 keep their own setting.
- New **Emergency exit** type for emergency-only doors: Font Awesome running-person icon in a
  starburst, listed under "Emergency: exits, rescue areas and kits", symbol only on the map by
  default.

### 2.8.0 (2026-10-14)

- New **Checkout** label type: Font Awesome barcode icon in a wide rectangle, listed under "Rooms
  and services", symbol only on the map by default.
- Removed the **Text only** type added in 2.7.0. No site was using it.
- Editor: each label's name now lines up with the rest of its row in the labels table.

### 2.7.0 (2026-10-14)

- New **Studio** label type: Font Awesome headphones icon in a parallelogram, listed under "Rooms
  and services", name shown on the map by default.
- New **Text only** label type: just its name on the map, centered on the spot, with no marker or
  icon. It's always listed under "Rooms and services" and isn't in the key.

### 2.6.0 (2026-10-13)

- New **Printer** label type: Font Awesome print icon in a trapezoid. Listed under "Rooms and
  services"; shows only its symbol on the map unless you turn its name on.

### 2.5.0 (2026-10-13)

- The shortcode no longer adds links to each floor above the maps. The page starts with the first
  floor's heading.

### 2.4.0 (2026-10-13)

- "Room or service" is now two types: **Room** (door icon, circle) and **Service** (service-desk
  bell icon, badge shape). Both are listed under "Rooms and services". Labels saved before 2.4.0
  become Rooms; edit any that are services and change their type.
- (2.3.0 was released and withdrawn the same day, so it's skipped.)

### 2.2.0 (2026-10-13)

- Markers show a Font Awesome icon in place of a letter: door (room), book
  (collection), restroom, elevator, stairs, person walking to an arrow (exit), wheelchair
  (emergency rescue area) and first-aid kit (emergency kit). Each type keeps its own shape.
- Markers are a little larger so the icons stay legible; names stay the same size.

### 2.1.1 (2026-10-13)

- The Add a label button is now **Add a label by typing its position**, with "Or click the map."
  next to it. Clicking the map is the usual way; the button is the keyboard way.

### 2.1.0 (2026-10-13)

- New "Show name on the map" checkbox for each label, so crowded maps can show just the symbol.
  It's on by default for rooms, services and collections, and off for the other types. Labels
  saved before 2.1.0 follow those defaults. The list under the map always shows every name.

### 2.0.0 (2026-10-13)

- The plugin no longer ships any maps. A fresh install has no floors; each floor's map is an SVG
  you upload. The built-in Wallace Library drawings are gone.
- SVG only: editors can upload `.svg` files, and unsafe SVGs are refused at upload.
- Floors from 1.1.0 keep their names and labels but need an SVG map. Data from 1.0.0 isn't carried
  over.

### 1.1.0 (2026-10-13)

- Floors are now set up in wp-admin: add, rename, reorder and delete floors, and give each one a
  built-in drawing or an image from the Media Library. Other sites can use their own maps.
- Sites upgrading from 1.0 keep the five Wallace Library floors and their labels.
- A floor whose image is missing still shows its list, with a note that the map isn't available.

### 1.0.1 (2026-10-13)

- Print: smaller map so a floor's key and list fit on the same page more often; the key no longer
  splits across pages.

### 1.0.0 (2026-10-13)

- First release: hand-traced drawings of the Main Level, Periodicals Level, Stacks Level (both
  boards joined at the match line), First Mezzanine and Second Mezzanine, with no labels.
- wp-admin → Floor Maps: click the map to add a label; edit, move and delete from the table; Save.
- `[floor_maps]` shortcode: server-rendered maps, a key, and a text list of every label.
