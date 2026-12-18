# Appearance

This page is for administrators who set the look of a Cinatra instance at `/configuration/appearance`: the theme pack everyone sees, the overrides on top of it, and the product name and marks. It also names the one setting every person holds for themselves: light or dark.

Back to the [Admin Guide](README.md).

---

## Two axes: mode and theme

Cinatra separates the **mode** from the **theme**.

- **Mode** is light or dark. Every person chooses it for themselves, and the choice applies at once in that browser. **System** follows the device. A new account opens light.
- **Theme** is the theme pack of the instance. An admin chooses it once, for everyone. The pack sets the colours, the radii, the type and the lines of every page, in both modes.

A person's mode never changes the instance's pack, and the pack never forces a mode.

## The theme pack

The **Theme pack** card lists the packs the instance ships:

- **Neutral (the default)**: the current look. New instances open with it.
- **Retro (the earlier look)**: the look Cinatra had before the neutral pack. It stays available for instances that prefer it. Nothing in it changes any more.

Pick a pack and save. Every signed-in person sees the new pack on their next page load; no reload of code is needed. The pack applies to the application, the marketplace pages, connector setup pages and artifact views alike.

Updates to a pack flow through your overrides: when a release changes a pack value, the instance takes the new value unless an override pins that token.

## Overrides

The **Overrides** card holds a diff on top of the pack: a list of token names with a value each, for both modes or for one mode. Use it to put the instance's accent on the controls, to change the radius, or to adjust one colour.

- **Token**: the name of a pack token, for example `--primary`. Only the names the pack declares are accepted; an unknown name is refused with a message at the field.
- **Applies in**: both modes, light, or dark.
- **Value**: a colour (`#rrggbb`, `rgb()`, `rgba()` or `oklch()`) or a length such as `14px`. The type must match the token's kind: a radius token takes a length, a colour token takes a colour.

Every value is checked on the server before it is stored. The checks are the contrast floors of the design system: text at 4.5:1 against its ground, boundaries and the focus ring at 3:1, the status colours kept apart from each other. The readings below the list follow the draft while you edit. A draft with an open issue cannot be saved; the **Save appearance** button names the number of open issues, and the server refuses the same draft with a message per field.

**Expert mode** admits the shadow tokens to the list. The same checks run; expert mode never skips a floor.

### Build from brand colours

The **Build from brand colours** panel derives a whole set of overrides from a few inputs, so you do not pick token by token:

- **Accent**: the brand colour. The builder takes it as given in light and lifts it in dark. When white text would fail on it, the builder darkens the light accent and says what moved.
- **Second accent** (optional): leave it empty to follow the accent.
- **Neutral tint** (optional): a hue for the greys. Leave it empty to keep the pack's greys.
- **Corners**: five steps from square to round, for both modes, or keep the pack's radii.

The preview shows the main surfaces in light and dark as you type. The derived set passes the same checks as a hand-written override; the status colours stay in their hue families and keep their distance from the accent. Approve the set to put it into the diff, then save.

## Branding

The **Branding** card holds your name and your marks, shown to everyone on this instance:

- **Product name**: shown in the title bar and on the sign-in page.
- **Mark URL**: a square logo, `https` or a path on this instance.
- **Wordmark URL**: a wide logo for the sidebar head and the sign-in page.

You may use your own mark. Do not alter the Cinatra logo, and do not use a name that can be confused with Cinatra. A small line "built with Cinatra" stays visible when the slot is filled; it has no switch.

## Saving, resetting, first paint

**Save appearance** stores the pack, the overrides and the branding together. The values are rendered on the server, so the first paint of the next request already shows them; nothing flashes.

**Remove all overrides and branding** empties the record. The instance falls back to the pack's own values and the Cinatra name and marks.

A fresh install, or an instance whose record was dropped, renders the neutral defaults.

## Who can change what

Only admins read or write the appearance record, through the screen or through the admin API. A signed-out visitor still receives the resolved presentation on the sign-in page: the pack, the overrides and the branding, with no access to the record itself.

Every save and every reset is recorded in the audit log with actor, action and time; see [Security](../../references/platform/security.md).

## Related

- [Setup and first run](setup-and-first-run.md): where appearance sits among the first-day settings.
- [Permissions](permissions.md): the admin role that gates `/configuration/*`.
- The design system behind the packs: [UI design system](../../references/design/ui-design-system.md).
