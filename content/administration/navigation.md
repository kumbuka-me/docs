# Navigation

Kumbuka builds its navigation tree from page paths. Folders without a page at their own path appear as **synthetic folders**, so they can be ordered and given icons just like page-backed entries.

## Change the order

Open **Administration → Navigation**. Use **Up** or **Down** on an entry to move it within its sibling group. Changes are saved directly; there are no position numbers to edit. Moving an entry in navigation does not rename or move the page itself and cannot move it into another folder.

Every sibling group has an independent order. Unconfigured entries use the default: folders first, then case-insensitive title order. **Reset siblings** removes the group's custom positions and restores that default without changing other groups.

The same order is used in sidebar, topbar, tree, and plugin subpage navigation. Positions are stored internally in PostgreSQL. When you move or rename a page subtree, its existing navigation metadata—including positions on synthetic folders—is moved with it.

## Navigation icons

The same administration view lets you assign icons to page and folder paths. For page content, tags, groups, and moving a page to a different path, see [Organizing pages](../content/organization.md).

## Static documentation sites

`kumbuka-cli` does not use the wiki's database. Configure ordered child-name arrays under `[navigation]` in `site.toml` instead; see [Static sites → Navigation order](../static-sites.md#navigation-order).
