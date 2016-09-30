# Starting from v0.3.0
In this release the `col_number_format` and `col_date_type` options are merged in a single `col_types` option defining the type of each column.

# Starting from v0.2.16
In this release the legacy cookie based persistence implementation has been removed, as a result the following configuration options will no longer be supported:
- `remember_grid_values`
- `remember_page_number`
- `remember_page_length`

# Unsupported options
If you previously used the `HTML Table Filter Generator` plugin, be aware the following configuration options are no longer supported:
- `exec_delay`
- `set_cookie_duration`
- `refresh_filters` (now `linked_filters`)
- `on_keyup` (now `auto_filter`)
- `on_keyup_delay` (now `auto_filter_delay`)