# Changelog

All notable changes to `qalainau/filament-warp-quicklook` are documented here.

## [1.7.1] - 2027-01-02

Run `php artisan filament:assets` after this update.

### Fixed

- Hovering or moving keyboard focus onto a link or button you put inside a marked cell (for example in `suffix()`) no longer shows the Quick Look hover card. Hovering the rest of the cell, or the entry's own `url()` link, still shows the card.

## [1.7.0] - 2026-12-31

Run `php artisan filament:assets` after this update.

### Added

- `QuickLook::cardInSlideOver()` shows the `cardActions()` buttons and the recent `entries()` in the slide-over too, so they can be used on a phone, where there is no hover card. Choose one of them with `cardInSlideOver(entries: false)` or `cardInSlideOver(actions: false)`. Off by default.

## [1.6.1] - 2026-12-31

Run `php artisan filament:assets` after this update.

### Fixed

- Inside a `RepeatableEntry`, `quickLook()` opened the record of the last row from every row. Each row now opens its own record. This also applies to `icon: true`.
- A link or a button that you put inside a marked cell, for example in `suffix()`, did not work: the click opened Quick Look. It now works as usual, and the rest of the cell still opens Quick Look.
- When the server answered with an error while the slide-over was opening, an empty slide-over stayed on the screen. It now says that the preview could not be loaded and has a “Try again” button.
- HTML entities such as `&#039;` were shown as they are when the text had no HTML tags. They are now shown as characters in titles, descriptions, details, badges and recent entries.
- On a phone, a long “Back to …” link ran under the close button of the slide-over and made it scroll sideways. It is now cut before the button.
- In a narrow column that wraps, the icon after the text could drop to a line of its own. It now stays with the last word.

### Changed

- The “Security” section of the README explains that a token is not tied to one user, and that page middleware does not protect the preview.

## [1.6.0] - 2026-12-30

Run `php artisan filament:assets` after this update.

### Added

- `quickLook(icon: true)` shows an eye icon (or an icon of your choice) after the text of a column or entry. With `textOpens: 'page'`, the text opens the page of the record and only the icon opens Quick Look.
- Several looks per model: `QuickLook::variant('compact', …)` describes a named look that starts from the default one, and `quickLook(look: 'compact')` chooses it per column, entry, select, link or row action.
- `Detail::badge()` shows a value in `details()` as one or several colored badges. Enums that implement `HasLabel`, `HasColor` and `HasIcon` bring their own label, color and icon.
- `QuickLook::entries()` lists the most recent related records under the details, such as the last three messages, each with a title, a date and a two-line excerpt. Entries the viewer may not see are left out.

### Fixed

- The hover card opened too far from its mark when the mark contained text hidden for screen readers. Hidden text is no longer measured.

## [1.5.2] - 2026-12-28

Run `php artisan filament:assets` after this update.

### Fixed

- The hover card could stay open after the pointer left the name: when the pointer crossed another Quick Look column on its way out, or when the table was refreshed while the card was open. It now closes.

## [1.5.1] - 2026-12-27

Run `php artisan filament:assets` after this update.

### Fixed

- Pressing Next, Previous or Back several times in a row, with the keys or the mouse, now moves once for every press. Before, presses made while a record was loading were partly lost.

## [1.5.0] - 2026-12-26

### Security

- A preview of a path in a row of a JSON column (`photos.0.path`) no longer opens a file only because its path stands in the row.

### Changed

- Such a preview opens only files with a generated name, as `FileUpload` gives them. To preview other files of a row, name an accessor of your model. Other previews work as before.

## [1.4.1] - 2026-12-22

### Fixed

- File previews read the type a storage disk reports more strictly (upper case, parameters and unusual image types), so only real images, PDFs and videos are shown in the browser and everything else is downloaded.

## [1.4.0] - 2026-12-13

### Added

- `QuickLook::copyable()` chooses which values on the card get a copy icon: `false` for none, or a list of detail labels such as `['Phone']` for only those rows. The default is unchanged (the description and every detail row). It applies to the hover card, the pinned card and the comparison table.
- `QuickLook::detailsLayout('stacked')` puts every detail value under its label.
- `QuickLook::dot()` shows a small colored dot after every mark of a record in tables, infolists and links, from the same rule as the badge (for example a red dot for customers with overdue invoices), so the list shows which records need a look before you hover. Its meaning is read by screen readers and, when there is no hover card, shown as a tooltip. It defaults to the badge text, or “Needs attention” in 10 languages.
- Attributes for browser tests that do not depend on CSS class names: `data-warp-quicklook-part="card"` (with `data-status`), `"slide-over"` and `"comparison"` (with `data-status` `open` or `closed`), `"pinned"`, and `data-warp-quicklook-dot` on marks with a dot. The README has a Playwright example that waits for the card.

### Fixed

- In panels with `->spa()`, clicking a value with `quickLook()` in a table whose rows are links (any resource table with a view or edit page) went to the row's page instead of opening the slide-over. Livewire starts that navigation when the mouse button goes down, before the click. The mark now keeps the press, and the rest of the row still opens the row's page.

### Changed

- The detail rows of a card now line up: the labels share one column as wide as the longest label on the card (at most half the card), and a long value such as “$13,246.25, $8,481.91 overdue since Nov 30” wraps on the right instead of moving under its label. A value that cannot wrap, such as an email address, keeps its width and the labels wrap instead. On screens up to 480 px wide every value is under its label, as before for long values.

## [1.3.1] - 2026-12-13

### Fixed

- Hover cards with many rows are no longer cut to a fixed height with a scrollbar that hides the Call, Send email and View details buttons. The card now shows its full height whenever the screen has room, moving up beside a row near the bottom of the screen. It only scrolls when it is taller than the screen, and a card above or below the link shrinks to the free space instead of covering the link.

## [1.3.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- German, French, Spanish, Italian and Brazilian Portuguese: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.2.0] - 2026-12-05

### Added

- Opt-in `quickLook(preview: true)` or a disk name previews PDFs, images and videos in hover cards and a wide slide-over, with authorized five-minute file URLs.

- Opt-in `quickLook(many: 'orders', limit: 20)` opens related records in an authorized, tenant-scoped list, with details, Back navigation and optional shared links.

- Opt-in panel `deepLink()` shares the open slide-over record through a signed URL, with a Copy link button and browser Back support. URLs remain unchanged by default.

- Optional `cardActions()` buttons on hover and pinned cards for calls, email, links, copying text and opening another viewable record. Shows up to three usable buttons; cards remain unchanged by default.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.1.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.0.2] - 2026-11-28

### Fixed

- **The slide-over could stay open and empty on a busy server, covering the table.** When Livewire dropped or cancelled the answer to opening a record (it does this under load, when you move away, or when you press next/previous quickly), the slide-over stayed open without its content and the page behind it could not be clicked. Opening is now asked once more, and if there is still no answer the slide-over closes. Hover cards and the pinned card are also asked once more instead of showing "not found". Previous/next and back are never sent twice (that would move two records), and none of these show an error in the browser console any more.

## [1.0.1] - 2026-11-19

### Fixed

- **`warpQuickLook is not defined` in the console** when a page re-renders with Livewire before Quick Look's script has arrived (for example when moving from another page to a list in a panel with other Warp plugins; Quick Look worked after a moment). Filament's `x-load` holds back the Alpine component until its script is downloaded, but a Livewire re-render inside another Alpine component evaluates `warpQuickLook()` earlier. Quick Look now registers an empty `warpQuickLook` in the panel's scripts, which the real one replaces when it arrives.

## [1.0.0] - 2026-11-19

### Added

- `->quickLook()` on every table column and infolist entry: a hover card on the related record, and a slide-over with its details on click. It follows the relationship in the column name (`customer.name`), a relationship you name (`->quickLook('order.customer')`), a closure that returns the record, or the row itself. `BelongsTo`, `HasOne`, `MorphOne`, `HasOneThrough` and `MorphTo` are supported; `card: false` and `slideOver: false` give only the click or only the card.
- Works without configuration for a model that has a resource in the panel: the card uses the record title and the global search details, the slide-over uses the infolist of the resource (or its form, read-only, or the record's attributes when the resource has neither).
- `QuickLook`, the description of how a model looks, written once per model: `title()`, `description()`, `image()`, `icon()`, `badge()`, `details()`, `schema()`, `actions()`, `openUrl()`, `width()`, `label()`. Put it in a static `quickLook()` method on the resource.
- `FilamentWarpQuickLookPlugin::look()` and `QuickLook::register()` for models without a resource (with `query()`, `authorize()` and `scopedToTenant()`), also outside a panel with `<x-warp-quicklook::host />`.
- Select eye buttons show a compact preview on hover or keyboard focus, with a **View details** button for the full slide-over. Candidates in the select's dropdown are previewed on hover or keyboard navigation without changing the selected value.
- `Select::quickLook()`: an eye button at the end of a select that opens the record currently chosen, even before the form is saved, without losing what was typed.
- `QuickLookAction`: a table row action that opens the slide-over of the row's record.
- The slide-over: previous and next through the records of the same table column (buttons, ↑ ↓ and J K, “3 of 25”), a related record inside it replaces the content with a Back link, footer actions and “Open page”, Ctrl or ⌘ + click to open the page in a new tab, focus returns to where it came from (after previous/next, to the record that was shown). It opens on top of other modals and Esc closes only it, takes the full width on a phone and a tap on touch screens. A record that is deleted or forbidden while it is open shows “not found” on the next request.
- A hover card with a loading state, a keyboard-focus trigger, Esc to close, a short browser cache that is dropped when another Livewire component finishes a request or the slide-over closes, and a reply that arrives late is ignored. Dates are written the way the locale writes them, in the Filament timezone.
- Keyboard in tables whose rows are links (`recordUrl()`): the cell link stays the tab stop, its card says “Press Space to view details”, and Space opens the details while Enter still follows the link.
- `<x-warp-quicklook::link>` and `QuickLook::attributes()` to use the same behavior in your own Blade views and in the output of other plugins.
- Panel settings: `hoverDelay()`, `cacheFor()`, `hoverCards()`, `indicator()`, `slideOverWidth()`.
- Permissions: a record the viewer may not see is not marked at all. Resources use `canView()`; other models use `authorize()` or the policy's `view`.
- Filament multi-tenancy: records are found with the resource's tenant-scoped query, or the ownership relationship of the panel for models without a resource; a model that cannot be scoped throws instead of showing everyone's records.
- Signed tokens (panel and tenant included) in the page, and a fresh lookup and permission check on every request. A wrong signature, a missing record, another tenant's record and a forbidden record all give the same “not found”. A key that does not fit the key column (integer, UUID, ULID, or anything the database rejects) is also “not found”, on SQLite, MySQL, MariaDB and PostgreSQL.
- Cards are drawn from plain text, never HTML; only `http(s)` and relative URLs are used.
- Ten languages: English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean, simplified and traditional Chinese.
- Works on the canvas table of Warp Table (`->warp()`): the dotted underline, the card, the details on click or Enter, previous and next, and the focus back on the viewed cell. Nothing to set up.
- **Static analysis**: the methods added with `macro()` (`->quickLook()` on columns, entries and selects) are known to Larastan: the plugin ships `extension.neon`, a PHPStan extension that reads Filament's macros (loaded automatically with `phpstan/extension-installer`; otherwise add it to `includes`). See “Static analysis” in the README.
- Hover cards sit right beside the visible text by default; `->quickLook(cardAnchor: 'column')` places them outside the column when scanning vertically. On narrow screens they use the space above or below.
- Pin a hover preview while browsing other records, with collapse, expand, and unpin controls. Pins are cleared when leaving the page.
- Compare a pinned preview with another record of the same model in a Filament modal. Preview fields are aligned, differing values highlighted, and both records are fetched again before display.
- One-click copying of preview descriptions and detail values, including pinned previews and comparison cells, using Filament’s standard clipboard component and feedback.
