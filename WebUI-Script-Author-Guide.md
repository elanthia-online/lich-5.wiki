# WebUI for Lich script authors

> [!WARNING]
> **Not released yet.** WebUI is not part of Lich 5.26.0. The earliest release that can include it is 5.27.0. Until then it lives in open pull requests [#1853](https://github.com/elanthia-online/lich-5/pull/1853), [#1854](https://github.com/elanthia-online/lich-5/pull/1854), [#1855](https://github.com/elanthia-online/lich-5/pull/1855), [#2423](https://github.com/elanthia-online/lich-5/pull/2423), [#2424](https://github.com/elanthia-online/lich-5/pull/2424) and [#2426](https://github.com/elanthia-online/lich-5/pull/2426). It is published here early so script authors can start preparing GTK conversions. Names and behavior can still change before release, and this page will be updated as the branch moves.
>
> Lich 5.26.0 ships the WebUI code but doesn't load it, which is why its changelog lists WebUI fixes. On 5.26.0, as on any release without WebUI, `Lich::API.webui_contract_version` is undefined. A build of the WebUI branch reports the Lich version it is based on (5.26.0 at the commit below). Check `Lich::API.webui_contract_version`, not the Lich version, and compare it with the contract version below.

This guide describes the script-author API on Lich 5 branch `webui/p27-beta-hardening` at commit `ec9347a4c5a61cf827b09566e6f111a01aaecf50` (WebUI contract `2.54.0`), the head of #2426 after the branch was rebased onto v5.26.0. This is branch behavior ahead of release. In a running Lich, call `Lich::API.webui_contract_version` to identify the loaded contract.

Contents

1. How it works
2. What it can do: the component catalog
3. Writing a native page
4. Settings forms, modals, timers
5. Converting an existing GTK script
6. Troubleshooting
7. Hosting, compatibility policy and lifecycle details

---

## 1. How it works

**WebUI hosts the graphical launcher and script windows.** Core uses WebUI directly. The `gtk3` declaration still exists in the Gemfile's `:gtk` group at this revision. `--no-gui` and its legacy alias `--no-gtk` disable presentation, including native script windows and the GTK compatibility bindings. Dependency checks are independent of presentation.

**One loopback host serves the windows.** Lich opens an owned app window using a short-lived, single-use launch URL. Treat the URL as a credential. On macOS the default host is an AppKit/WKWebView helper with nonpersistent storage. A failed helper build can fall back to Chrome or Chromium with reduced window capabilities. On Windows, discovery tries Chrome, then Edge. Linux discovery tries Chrome, then non-snap Chromium. Chromium-family app windows use temporary browser profiles. Set `LICH_WEBUI_BROWSER` to select a browser for script windows. The saved launcher Browser path applies only to the launcher and takes precedence there.

**Scripts supply state and describe controls.** The render block builds a Ruby component tree. Lich validates and renders it. Keep game state and settings in Ruby and call `webui_refresh` when the view should update. Each attached viewer can hold its own draft for fields such as `value`, `checked` and `selected`.

**Capture the owner on the script thread.** Use `Script.current` when creating the page. Normal script termination retires that owner's pages, callbacks, timers and modals. Events run serially on the owner's dispatcher, and eligible pending events such as rapid input changes can coalesce. The dispatcher and background renders run on host threads where `Script.current` is unavailable. Explicit `webui_refresh` runs the render block on its caller. Keep callbacks and renders short, and use a Ruby queue to send game I/O or script-scoped persistence back to your script thread.

**Choose an authoring interface.**

- Use declarative pages (`Lich::API.webui_page`) for new scripts.
- The imperative adapter (`Lich::API.webui_adapter`) manages opaque control handles and underlies the bounded GTK migration shim. See [Imperative adapter](#imperative-adapter) and [Converting an existing GTK script](#5-converting-an-existing-gtk-script).

```text
Script thread                 Shared WebUI host                 App window
register, refresh ----------> validate and store initial tree
start, open ----------------> start listener and open window -> launch
                              accept viewer attachment <------- attach
                              send current tree --------------> render
                              owner callback queue <----------- event
receive work from callback <- queue script-side work
update state, refresh ------> send updated tree --------------> render
script ends ----------------> retire owner's UI --------------> close
```

---

## 2. What it can do: the component catalog

The catalog covers all 30 contract types. Inspect the running contract from Lich with `;e pp Lich::API.webui_schema(:text_input)`. The immutable schema lists `:properties` (shape, required/default fields and scope), `:events` (payload and terminal flags), `:children` and, where applicable, `:child_properties`. Omitted scope denotes a shared property. The validator also enforces relationships such as range, slot and table-row validity.

### Structure

| Type | Purpose | Notable properties |
|---|---|---|
| `page` | Window root (implicit) | `title`, `size: [w,h]`, `position`, `theme: :light/:dark`, `density: :compact`, `bare: true` (no chrome) |
| `stack` | Vertical or horizontal box | `orientation`, `gap` |
| `columns` | Fixed column set, children go in named slots `'0'..'n-1'` | `count`, `weights`, `compact`, `row_align` |
| `grid` | Cell grid with placement | `cols`, child `placement: { column:, row:, span:, row_span: }` (one-based) |
| `tabs` | Notebook | `names: [...]`, children use `slot: 'Tab name'`, `selected`, event `select` |
| `group` | Labelled frame, optionally collapsible or a menu/popover container | `label`, `collapsible`, `menu: :context/:submenu/:popover` |
| `expander` | Collapsible section | `label`, `open`, event `toggle` |
| `split` | Paned, slots `first`/`second` | `orientation`, `position` (percent), event `move` |
| `scroll` | Scrollable region | `max_height`, `fill`, `scroll_to`, event `scrolled` |
| `overlay` | Stacked or absolutely positioned children | `positioned`, child `placement: { x:, y:, z: }` |
| `divider` | Separator | `label` |

### Display

| Type | Purpose | Notable properties |
|---|---|---|
| `text` | Plain text, with wrap, ellipsis and tone | `content`, `wrap`, `line_limit`, `ellipsize`, plus shared `tone`, `emphasis`, `font_style` |
| `markdown` | Rendered Markdown (up to 65,536 characters) | `content` |
| `log` | Bounded, auto-following line log | `lines`, `max_lines` (up to 10,000), `follow`, `wrap` |
| `progress` | Progress bar | `value` 0.0..1.0, `label`, `indeterminate` |
| `image` | Image from an approved data asset | `src`, `alt`, `scale` |

### Inputs

| Type | Value | Events |
|---|---|---|
| `button` | none | `activate` (terminal) |
| `toggle` | bool, `appearance: :checkbox/:button/:switch/:menu` | `change`, `activate` |
| `checkbox` | bool | `change` |
| `radio` | `selected:` holds the option value, requires `label:`, `group:`, `options:` | `change` |
| `radio_option` | bool, individually placed members sharing a `group` | `change`, `activate` |
| `text_input` | string, `change_mode: :commit` (default) or `:input` | `change`, `focus`, `blur`, `submit` |
| `password_input` | ephemeral browser input, submitted as a `SensitiveValue` | `submit` only |
| `textarea` | multiline string | `change`, `blur` |
| `number_input` | number with `min`/`max`/`step` | `change` |
| `slider` | number with `min`/`max`/`step` | `change` |
| `select` | string from `options`, optionally `editable` | `change` |

A `number_input` clamps a typed value that is out of range the way a GTK spin button does: on blur and at submit, it is brought back inside `min`/`max`. A value above the maximum becomes the highest legal step at or below it, rounded to the step's precision. While the user types past a bound (a positive number above the maximum, or a negative number below the minimum), the live `change` event reports that bound without changing the text, so a script that saves live values gets what blur or submit would produce; a value short of the minimum is treated as the start of a longer number and reports nothing until blur. A render that arrives while the user is still typing leaves the value alone. The server still refuses out-of-range values, so validate values your script sets itself.

`select` and `radio` take `options: [{ value: 'fast', label: 'Fast' }]`. Text inputs use `value:`. A checkbox, toggle or radio option uses `checked:` and emits `payload[:value]`. The schema gives the initial values required by each component.

Common attributes include `disabled:`, `hidden:`, `tooltip:`, `align:`, `margin:`, sizing hints and accessibility labels. Styling such as `tone:`, `emphasis:` and color overrides varies by component. Where supported, `sensitive: true` gives a value the sensitive submission rules. Use `disabled: true` to disable a control.

### Tables, dialogs and drawing

- `table` takes `columns: [{ key:, label:, ... }]` and `rows: [{ key:, cells:, ... }]`. Use stable row keys and map cells by column key. Tree rows can name a parent row key with `parent:`. The table supports sorting, `search_column:`, `selection: :none/:single/:browse/:multi`, and same-page transfers between tables with the same `transfer_group:`. The script owns all row mutations.
- Table event payloads include `row_activate` (`:row`, optional `:column`), `selection_change` (`:rows`), `cursor_change` (`:row`, optional `:column`), `cell_edit` (`:row`, `:column`, `:value`), `row_toggle` (`:row`, `:expanded`), `sort_change` (`:column`, `:direction`), `column_activate` (`:column`) and `row_drop` (`:source` component ID, `:row`). Bind the events you need. For editable cells use a column `editor: { type: :text }` or the schema's `:number`, `:checkbox` or `:select` shape. Apply accepted edits to your Ruby row model and refresh.
- `dialog` is the underlying dialog component. Use `webui_modal` for the managed result, viewer policy, timeout and cleanup.
- `composite` is a bounded drawing surface with `width:`, `height:`, `layers:` and optional zoom and hit events. Supported layers include rectangles, markers, images, bars, labels and hit regions. See `webui_schema(:composite)` and `lib/webui/contract/composite.rb` for the layer records. With `surface_events` on, a modified click goes to `surface_activate`, not to a hit region's `region_activate`, and its `modifiers` lists `ctrl`, `shift`, `alt` and `meta` (Cmd). On macOS, Ctrl+click is the context-menu click and arrives as a `secondary` click, so bind Cmd (`meta`) there for actions that use Ctrl+click on other platforms.

For a local image, register a directory in an approved data root with `Lich::WebUI.service.register_files(alias_name, directory, owner: owner)`. It returns a prefix such as `/files/my-alias/`. Append the URL-encoded relative filename and use that URL as `image(src: ...)` or an image layer's `src:`. Use a unique alias and supported files such as PNG or JPEG. The owner lifecycle revokes the alias.

### Page facilities

Call these on the render builder. Each receives one value, such as `ui.presentation(always_on_top: true, opacity: 0.9)`, `ui.geometry(width: 480, height: 320)`, `ui.focus(entry.cid)`, `ui.accelerators([{ keys: 'Ctrl+S', target: save.cid, event: 'activate' }])`, `ui.notify(text: 'Saved', level: :info)` or `ui.announce(text: 'Saved', politeness: :polite)`. An accelerator must name a bound event on an existing component. Focus must target a focusable component. OS-level presentation varies by host. Check `page.presentation_support` and `page.degradations` when a request depends on native support.

### Page lifecycle events

Bind these with `on:` in `webui_page`. `attach` and `detach` concern a viewer connection. A transient disconnect can resume. `close` reports a user/window close, including certain failed launches. Calling `Lich::WebUI.close(page)` or terminating the owner removes the page without a synthetic user-close callback. `configure` carries measured `:width`, `:height`, `:position` and optional `:monitors`. `window_state` carries `:minimized`. Use `webui_schema(:page)[:events]` for keyboard and pointer payloads and the complete list.

### Hard limits worth knowing

String limits count characters. Short labels allow 512, single-line inputs and body fields 8,192, and Markdown and multiline inputs 65,536. `ui.text` splits long plain content into fragments of up to 8,192 characters, subject to the fragment and wire limits. A page allows 20,000 components, 1,024 children per parent and depth 64 including the root. Tables allow up to 64 columns and 10,000 rows. The separate serialized JSON budgets are 2 MiB per message, 512 KiB for event payloads and 1 MiB for submissions. Field or tree violations can raise at render time. An oversized outgoing render can also fail at delivery.

---

## 3. Writing a native page

### The minimum

```ruby
# ;counter
return unless Lich::WebUI.presentation_enabled?

owner = Script.current
count = 0
closed = Queue.new
page = Lich::API.webui_page(owner: owner, id: 'counter', title: 'Counter',
                           on: { close: proc { closed << true } }) do |ui|
  ui.text(key: 'count', content: "Count: #{count}")
  ui.button(key: 'inc', label: 'Increment', on: { activate: proc {
    count += 1
    Lich::API.webui_refresh(page)
  } })
end

begin
  Lich::API.webui_refresh(page)
  Lich::API.webui_start
  closed.pop if Lich::API.webui_open(page: page)
ensure
  Lich::WebUI.close(page)
end
```

The builder is both the block argument and `self` while rendering. Capture script state or a callable before declaring the page, or call your own helpers on an explicit object.

Registration returns a page without rendering or opening it. Call refresh, start and open in that order. Reopening reuses a live owned window. Continue your script's normal work or wait on its thread while the window is needed. Here the close callback signals the script thread so it can release the page and exit.

### Author API at a glance

| Call | Result and use |
|---|---|
| `webui_page(owner:, id:, title:, props: {}, on: {}) { \|ui\| ... }` | Registered `Page`. An ID is unique for this owner and uses 1 to 128 characters from letters, digits, `_`, `.`, `:` and `-`. |
| `webui_refresh(page)` | Renders on the calling thread and returns a revision number. More recent work can supersede it. |
| `webui_start` | Starts or returns Lich's shared host. |
| `webui_open(page: page)` | Returns true for a successful open or reuse. Returns false when presentation is disabled or the opener fails. Can raise, for example if presentation is enabled and the listener has yet to start or the page was removed. |
| `webui_launch_url(page: page)` | Issues a short-lived, single-use link for a running host. The normal app-window flow uses `webui_open`. Omitting `page:` in either method targets the page selector. |
| `webui_schema(type)`, `webui_contract_version` | Frozen schema and version string. An unknown component type raises `UnknownTypeError`. |
| `webui_adapter(owner:, viewer: nil)` | Hosted imperative port for one owner. |
| `webui_modal(**options) { \|ui\| ... }` | Nonblocking owner-scoped dialog returning a `Future`. |
| `webui_terminate_owner(owner)` | Retires the owner and returns the removed pages. Lich handles this on script death. |

These calls are on `Lich::API`. Module helpers such as `close` are on `Lich::WebUI`. Use `close(page)` for one page. Leave the shared service running for other consumers.

### Keys and identity

The builder returns a draft reference with a component ID (`.cid`). The ID comes from the parent, type and explicit `key:` or position among unkeyed siblings. Pass draft references to the current render's submission helpers and use their CIDs in callbacks. Use `ui.collection(items) { |item, index| ... }` for variable-length lists. Every child added to that collection's parent must have a key. Use a stable record ID to preserve identity when items reorder. Duplicate IDs, such as the same type and key under one parent, raise `IdentityError`.

A control's ID can change because an unkeyed sibling was added or removed before it, for example when a status line appears above a form. When that happens, the viewer's state stays with the control: typed text, ticks, selections, unsent drafts and keyboard focus. A control whose key changes is a new control. An unkeyed control that moved among its siblings is not followed. Neither is one that can no longer be told apart from a look-alike. Give rows and repeated controls keys.

### Reading input values

An `on: { event_name: proc { |ev| ... } }` callback receives an event context. Use `ev.payload` for validated event-specific fields, `ev.viewer_id` to identify the originating attachment, and `ev.component.cid` for the current control when present. For example, a text input's `change` handler reads `ev.payload[:value]`. `change_mode: :commit` uses the browser's committed change event, and `:input` also reports changes while typing.

When Save needs several fields together, declare its submission scope. The terminal event carries one validated snapshot from the originating viewer. The script owns any additional validation and persistence.

```ruby
name = ui.text_input(key: 'name', value: cfg[:name])
limit = ui.number_input(key: 'limit', value: cfg[:limit], min: 0, max: 100)
ui.button(key: 'save', label: 'Save', submit: [name, limit], on: { activate: proc { |ev|
  # save_requests is a Queue consumed by the owning script thread.
  save_requests << { name: ev.submission[name.cid], limit: ev.submission[limit.cid] }
} })
```

```text
Viewer A draft ---- Save ----> validated submission ----> script's Save handler
Viewer B draft ---- stays with Viewer B ----------------> available on B's Save
```

Index `ev.submission` by CID. Accessing an undeclared CID raises `KeyError`. Use `ui.submit(save, [name, limit])` when the Save control appears before the inputs in the builder. To catch Enter on a text field, bind its terminal `submit` event and declare the fields that it submits.

A `password_input` has no initial `value:` property. Include it in a button's submission or scope its own `submit` event. The callback receives a one-shot `SensitiveValue` carrier. Use `ev.submission[password.cid].consume { |value| ... }` within that callback for the operation that needs it. The carrier redacts ordinary inspection, and Lich discards unconsumed values when dispatch ends. Keep plaintext out of settings, logs and retained state.

### Reading or changing a rendered property

`page.get(cid, property = :value, viewer: nil)` returns a property value. `page.set(cid, property, value, viewer: nil, refresh: true)` validates and schedules a refresh, returning nil. Leave `refresh:` at its default. The imperative adapter passes `false` because it publishes its own render after the callback. `:value` maps to `:checked` for checkbox-style controls and `:selected` for radio groups. For viewer-scoped properties, use the callback's viewer context or supply an attached viewer ID outside a viewer callback, even when only one viewer is open. Sensitive values use the submission path.

A refresh rebuilds shared state and supplies defaults for new inputs and attachments. A viewer keeps its existing state for an input, including when the input's ID moved (see [Keys and identity](#keys-and-identity)). When a control disappears, its viewer values are set aside. They come back only if a control reappears in the same place and declares the same values. A control anywhere else starts from the values the render declares. For an explicit Reset, set the affected properties for that viewer or change the input keys to create new identities and defaults. A shared-property `set` is itself an override on future renders for the same CID, so use render-owned state for ordinary display updates.

### Layout example

```ruby
ui.tabs(key: 'main', names: ['Hunt', 'Loot'], selected: 0, on: { select: proc {} }) do
  ui.stack(slot: 'Hunt', gap: 6) do
    ui.columns(count: 2, weights: [3, 1]) do
      entry = ui.text_input(slot: '0', key: 'target', label: 'Target', value: target)
      ui.button(slot: '1', key: 'go', label: 'Go', submit: [entry], on: { activate: proc { |ev|
        hunt_requests << ev.submission[entry.cid]
      } })
    end
    ui.log(key: 'out', lines: output_lines, max_lines: 500)
  end
  ui.scroll(slot: 'Loot', max_height: 400) do
    ui.table(key: 'loot',
             columns: [{ key: 'item', label: 'Item', sortable: true }, { key: 'qty', label: 'Qty', align: :end }],
             rows: loot.map { |l| { key: l.id.to_s, cells: { 'item' => l.name, 'qty' => l.qty.to_s } } },
             selection: :single,
             on: { row_activate: proc { |ev| sell_requests << ev.payload[:row] } })
  end
end
```

This fragment goes in a render block. The script thread handles `sell_requests` and `hunt_requests` (Ruby queues); keep the handlers themselves short. Named-slot parents normally require one child per occupied slot. A button's optional `content` slot takes one `text` child. Tabs also support start/end actions via `placement: { tab_action: :start }` without a page slot. Stack and group take children in order. Grid supports one-based `placement: { column: 1, row: 1 }`.

### Closing and cleanup

- `Lich::WebUI.close(page)` unregisters and closes that page, returning the removed page or nil. To display UI after this, register a new page. A user closing an owned window can leave the page registered for a later reopen.
- `Lich::WebUI.before_owner_terminate(owner: owner) { |dying_owner| ... }` registers an owner-scoped hook before script-death cleanup. It runs on a host thread. The cleanup wait is bounded to five seconds per hook, and a late hook can continue after page retirement. Use it for short cleanup of already-known resources.
- `page.window_geometry` returns the last measured bounds (or nil) and remains readable after page removal. Lich persists available geometry when a page has no `configure` handler. A page with a `configure` handler owns its geometry policy.

### Imperative adapter

`adapter = Lich::API.webui_adapter(owner: owner, viewer: nil)` creates the migration port. Typical operations are `create(type, props)` (returns a handle), `attach(parent, child, index = nil, placement: nil)`, `bind(handle, event, callable)` (returns a binding ID), `unbind(binding_id)`, `get(handle, property)`, `set(handle, property, value)` and `destroy(handle)`. Handles belong to one adapter. To change a published viewer-local property, supply the adapter's `viewer:` or act in the originating callback. Before publication, unattributed writes can initialize defaults. Viewer-local reads require viewer attribution. Writes made during one callback, including a published control's viewer values and GTK shim widget writes, go out together in one render after the callback returns. On a native page, each `page.set` schedules its own refresh.

The first valid publication of a `:page` root requests a host-owned window. `present(root_handle)` requests presentation again after pending state is published. Destroying a root closes its published page. Consult `lib/webui/adapter.rb` and `lib/webui/adapter/` for migration-specific operations.

---

## 4. Settings forms, modals, timers

### Settings forms

`Lich::WebUI::SettingsForm` is a ready-made "edit a hash of settings, Save or Cancel" window, which is most of what GTK setup windows ever did. It renders fields from a declaration, groups them (optionally as tabs), validates through your `normalize` proc, and returns the accepted hash or nil:

```ruby
result = Lich::WebUI::SettingsForm.edit(
  owner: Script.current, id: 'setup', title: 'MyScript setup',
  values: { 'enabled' => true, 'room' => 0, 'mode' => 'fast' },
  fields: [
    { key: 'enabled', type: :checkbox, label: 'Enabled', group: 'General' },
    { key: 'room', type: :number_input, label: 'Room', min: 0, max: 99_999, group: 'General' },
    { key: 'mode', type: :select, label: 'Mode',
      options: Lich::WebUI::SettingsForm.choice_options(%w[fast safe]), group: 'Advanced' },
  ],
  tabbed: true,
  normalize: proc { |draft|
    raise ArgumentError, 'Room must be set' if draft.fetch('room').zero?

    draft
  }
)
result&.each { |key, value| CharSettings[key] = value }
```

Give each editable field an initial entry in `values:` with the same key. Substitute your script's current settings for the defaults above. `edit` returns the accepted hash or nil when canceled, closed, or the launch was refused. Use it on the script thread. For separate presentation and wait use `form = Lich::WebUI::SettingsForm.new(...)`, `form.show` and `form.wait`. Waiting inside a WebUI callback raises `Dispatcher::ReentryError`.

`normalize` receives a copy of the submitted settings on the dispatcher and must return a Hash. Raise `ArgumentError` with a user-facing message to keep the form open and show the error. Keep persistence on the script thread after `edit` returns. `CharSettings[key] = value` writes the setting. The deprecated `CharSettings.save` is unnecessary.

For forms with caller-owned Add/Delete lists, see `ListSettingsForm.text_list_spec(value:, add:, delete:, label: '', clear_after_add: false)` and `ListSettingsForm` in the source. Its callbacks carry out the mutations as actions occur. Set the list's draft and persistence policy in your script if Cancel must discard those changes.

### Modals

`webui_modal(owner:, id:, title:, buttons:, no_viewer:, body: nil, default_button: nil, timeout: nil, credential: false, props: {}, page_props: {}, on_response: nil, &content)` returns a `Future`. It presents through an existing viewer for the same owner. Open the owner's app window first when a visible response is required.

```ruby
future = Lich::API.webui_modal(
  owner: Script.current, id: 'confirm', title: 'Apply settings?',
  body: 'Apply your draft to this character?',
  buttons: [{ id: 'apply', label: 'Apply' }, { id: 'cancel', label: 'Cancel' }],
  no_viewer: :wait, timeout: 60
)
answer = future.await
apply_settings if answer.button == 'apply' && answer.reason.nil?
```

Choose a no-viewer policy. `:abort` completes with a nil button and `:no_viewer`. `:default` returns the declared `default_button` and `:no_viewer`. `:wait` holds for an attachment and is unavailable for credential dialogs. A newly opened window only counts after attachment. Losing the last active or resumable viewer reapplies the policy. The modal's optional deadline is an integer in seconds from 1 to 86,400.

An ordinary button response has a button ID and nil reason. Other results include `:timeout`, `:no_viewer`, `:cancelled`, `:terminated` and `:error`; handle the case of a nil button. If supplying `on_response:`, it receives the event and future, and owns completion through `future.resolve(button: ...)` or `future.cancel`. For a custom form, the content block receives the builder and, with `on_response:`, the dialog reference for `ui.submit(dialog, inputs)`.

Await on your script thread. `future.await(timeout: seconds)` can return nil without canceling the modal. From a callback, register `future.then { |result| ... }` and return. The continuation runs on whichever thread resolves the future, or immediately on the registering thread if already resolved. Send game I/O back to the script thread.

### Timers and deferred work

GTK scripts used `GLib::Timeout.add` and `Gtk.queue`. The native equivalents live on the owner's dispatcher:

```ruby
queue = Lich::WebUI.callback_queue(owner: Script.current)
queue.call { refresh_from_game_state }          # ordered, never coalesced, returns :queued

sched = Lich::WebUI.callback_scheduler(owner: Script.current)
handle = sched.schedule(1000) { update_timers; true }  # interval in ms; truthy result repeats
# Later, to stop repeating:
sched.cancel(handle)
```

Schedule a bounded integer interval in milliseconds. Return a falsey value for one-shot work, or retain the ID and use `cancel` to stop future ticks. Scheduled work shares the UI dispatcher. For game-watching and game I/O, use your script's own thread and refresh when the display changes.

---

## 5. Converting an existing GTK script

### Step 0: does it still run under the shim?

Check the behavior you depend on under the shim. The branch includes pinned excerpts for specific scripts and operations, with some fixtures based on corrected candidates. Use `spec/fixtures/webui/` and the corresponding acceptance specs to identify coverage. Test opening, editing, saving, closing and reopening the actual script on the target host before depending on it. The shim supplies a bounded set of widgets, signals, local Builder XML, stores and dialogs in `lib/common/script_scope/gtk/`.

- Inside script scope, `require 'gtk2'`, `require 'gtk3'` and `require 'pango'` resolve to the script-local shim. Recognized attempts to load the native GTK stack or its dependencies through Ruby's loaders are refused with `UnsupportedOperation`. With `--no-gui`, `HAVE_GTK` is false and the compatibility requires raise `LoadError`.
- While the shim is presenting, a script's `Gem.loaded_specs['gtk3']` reports a `gtk3` entry, so the usual "is GTK installed?" check passes. The entry exists only in the script's view: everything else is the real RubyGems, and code outside scripts sees the real `Gem.loaded_specs` unchanged.
- `Gtk.main` and `Gtk.main_quit` report a main-loop omission and return immediately. `Gtk.main_level` returns 1, so the common `Gtk.main if Gtk.main_level.zero?` guard skips the call.
- `GLib::MainLoop.new.run` blocks the calling thread until that loop's `quit` is called or the script's session ends. Call `run` from the script's own thread: it is refused inside a callback, where it would hold the dispatcher the loop depends on. Only the owning script can call `quit`, and `quit` on a loop that is not running does nothing, as in GTK.
- A script that ends its body with shim UI work still queued and not yet started keeps running. The common legacy pattern is to queue the window with `Gtk.queue` and then let the body end. The script waits until that work has run and every window it shows is closed, and it stays in `;list` until then, so starting it again gets the usual "already running" message. `;kill` ends it at once. A body that ends with nothing pending, a body that fails, and a script that registered exit handlers (`before_dying`/`Script.at_exit`) all stop at body end as before. Queued work that never starts stops the wait after 30 seconds.
- Make GTK calls in the owning script/session. `Gtk.queue { ... }` submits to that owner's dispatcher from an attributed context. A detached thread with no owner or compatibility session cannot use it to acquire ownership.
- Unsupported widgets, properties and signals can raise attributed errors. Calls that have a GTK meaning the browser can't honor are accepted and logged once to the Lich debug log instead. Examples are pointer and `size-allocate` signals (kept but never delivered), `can_focus=`/`can_default=`, and `SizeGroup` membership across windows. Some presentation features, including custom Cairo drawing, also report a degradation instead of raising. Builder loads validate the supported XML subset before publication, and a failed load leaves prior successful objects intact. An unhandled `BuilderError` on the shim queue can stop the owner.
- `map` and `realize` follow a widget's effective visibility: a widget is mapped when it and its ancestors are shown in a presented window. A widget that was never shown (for example after `window.show` without `show_all`) still displays when its window opens, but it is not mapped, and its `map` and `realize` handlers first run when it is shown.
- A top-level `include` of a module the script defined itself works as in Ruby for the cases scripts use: include order, helpers and constants from the module, and methods added later. The script's own constant wins over a top-level constant of the same name. Full Ruby module semantics are not in scope.

For new scripts, use native pages. For existing scripts, preserve game behavior and settings while converting the GUI. The shim covers established usage within its mapped subset.

### Step 1: separate state from widgets

GTK code stores state *in* widgets: `entry.text`, `check.active?`, `store.each`. Pull that state into plain Ruby first: a Hash or Struct that the script owns, with the widgets as a view of it. Once the script works that way under the shim, the rewrite is mechanical.

### Step 2: map widgets to components

| GTK | WebUI |
|---|---|
| `Gtk::Window` | the page itself (`webui_page`), `props: { size: [w, h] }` |
| `Gtk::Box` vertical / horizontal | `stack(orientation:)` |
| `Gtk::Grid`, `Gtk::Table` | `grid(cols:)` with `placement:` |
| `Gtk::Notebook` | `tabs(names:)` with `slot:` children and a `select` handler |
| `Gtk::Frame` | `group(label:)` |
| `Gtk::Paned` | `split(orientation:)` with `first`/`second` slots |
| `Gtk::ScrolledWindow` | `scroll` |
| `Gtk::Expander` | `expander` |
| `Gtk::Label` (with markup) | `text` (use `tone`/`emphasis`, or `markdown`) |
| `Gtk::Entry` / `SearchEntry` | `text_input` (`search: true`) |
| `Gtk::TextView` read-only log | `log` |
| `Gtk::TextView` editable | `textarea` |
| `Gtk::Button` | `button` |
| `Gtk::CheckButton` | `checkbox` |
| `Gtk::ToggleButton` / `Switch` | `toggle(appearance: :button / :switch)` |
| `Gtk::RadioButton` group | `radio(options:)` or independent `radio_option(group:)` |
| `Gtk::ComboBoxText` | `select` (`editable: true` for ComboBoxEntry) |
| `Gtk::SpinButton` | `number_input(stepper_buttons: true)` |
| `Gtk::Scale` | `slider` |
| `Gtk::ProgressBar` | `progress` |
| `Gtk::TreeView` + `ListStore` | `table(columns:, rows:)` |
| `Gtk::TreeView` + `TreeStore` | `table` with `parent:` on rows |
| `CellRendererText` editable | column `editor: { type: :text }` and `cell_edit` event |
| `CellRendererToggle` | column `editor: { type: :checkbox }` |
| `Gtk::MessageDialog`, `Gtk::Dialog` | `webui_modal` |
| `Gtk::Menu` / `MenuBar` / `Popover` | `group(menu: :context / :submenu / :popover)` with `toggle(appearance: :menu)` and `radio_option(appearance: :menu)` children |
| `Gtk::HeaderBar`, `keep_above`, opacity | Page `bare:` / layout for chrome, `presentation(...)` for supported window requests |
| `Gtk::AccelGroup` | `accelerators` facility |
| `Gtk::Builder` XML | no equivalent; write the builder block in Ruby |
| `signal_connect('clicked')` | `on: { activate: proc }` |
| `signal_connect('changed')` | `on: { change: proc }` |
| `signal_connect('delete-event')` | page `on: { close: proc }` for notification after close |
| `GLib::Timeout.add` | `callback_scheduler(owner:).schedule` |
| `Gtk.queue { }` | `callback_queue(owner:).call { }` or just `webui_refresh` |
| `window.show_all` | `webui_refresh` + `webui_start` + `webui_open` |
| `window.destroy` | `Lich::WebUI.close(page)` |

### Step 3: invert the control flow

GTK: build widgets once, then mutate them in signal handlers. WebUI: hold state, render from state, and in handlers change the state then call `webui_refresh`. A typical GTK handler like

```ruby
button.signal_connect('clicked') do
  label.text = "Count: #{count += 1}"
  store.append[0] = "line #{count}"
end
```

becomes

```ruby
ui.button(key: 'add-line', label: 'Add line', on: { activate: proc {
  count += 1
  lines << "line #{count}"
  Lich::API.webui_refresh(page)
} })
```

with `text(content: "Count: #{count}")` and `log(lines: lines, ...)` in the render block.

### Step 4: a worked conversion

Before, a typical setup window:

```ruby
require 'gtk3'
result = Queue.new
window = Gtk::Window.new
window.title = 'MyScript setup'
box = Gtk::Box.new(:vertical, 5)
enabled = Gtk::CheckButton.new('Enabled')
enabled.active = !!CharSettings['enabled']
room = Gtk::SpinButton.new(0, 99_999, 1)
room.value = CharSettings['room'].to_i
save = Gtk::Button.new(label: 'Save')
save.signal_connect('clicked') do
  result << { 'enabled' => enabled.active?, 'room' => room.value.to_i }
  window.destroy
end
[enabled, room, save].each { |widget| box.add(widget) }
window.add(box)
window.signal_connect('destroy') { result << nil }
window.show_all
result.pop&.each { |key, value| CharSettings[key] = value }
```

After, with the settings form helper:

```ruby
result = Lich::WebUI::SettingsForm.edit(
  owner: Script.current, id: 'setup', title: 'MyScript setup',
  values: { 'enabled' => !!CharSettings['enabled'], 'room' => CharSettings['room'].to_i },
  fields: [
    { key: 'enabled', type: :checkbox, label: 'Enabled' },
    { key: 'room', type: :number_input, label: 'Room', min: 0, max: 99_999 },
  ]
)
result&.each { |key, value| CharSettings[key] = value }
```

After, using a custom page for a layout the form helper does not cover:

```ruby
return unless Lich::WebUI.presentation_enabled?

owner = Script.current
enabled = !!CharSettings['enabled']
room = CharSettings['room'].to_i
done = Lich::WebUI::Future.new
page = Lich::API.webui_page(
  owner: owner, id: 'setup', title: 'MyScript setup', props: { size: [360, 200] },
  on: { close: proc { done.cancel } }
) do |ui|
  ui.stack(gap: 6) do
    en = ui.checkbox(key: 'enabled', label: 'Enabled', checked: enabled)
    rm = ui.number_input(key: 'room', label: 'Room', value: room, min: 0, max: 99_999)
    ui.button(key: 'save', label: 'Save', variant: :primary, submit: [en, rm], on: { activate: proc { |ev|
      done.resolve(button: { 'enabled' => ev.submission[en.cid], 'room' => ev.submission[rm.cid] })
    } })
    ui.button(key: 'cancel', label: 'Cancel', on: { activate: proc { done.cancel } })
  end
end

begin
  Lich::API.webui_refresh(page)
  Lich::API.webui_start
  if Lich::API.webui_open(page: page)
    done.await.button&.each { |key, value| CharSettings[key] = value }
  end
ensure
  Lich::WebUI.close(page)
end
```

The first Save or Cancel outcome wins. A closed window cancels via its callback. The script thread persists only an accepted snapshot.

### Step 5: things that have no direct replacement

- **Custom drawing**. Replace Cairo and `DrawingArea` with the supported `composite` layers, a registered image, or ordinary components.
- **Images**. Pass a registered image URL instead of a filesystem path to `image(src:)`.
- **Clipboard, file choosers, system tray**: not in the contract. Under the shim, `Gtk::Clipboard.get` and `Gtk::Clipboard.get_default` return a stand-in. Copying with `set_text` or `text=` raises `UnsupportedOperation`, so a script that rescues it can tell the user nothing was copied; reads return nil.
- **CSS theming**: use `tone`, `emphasis`, colour overrides and `theme: :dark`. There is no stylesheet hook.
- **Shared UI**. Give a page one owner and have that script coordinate any shared model.

---

## 6. Troubleshooting

- **No window opens.** Check `Lich::WebUI.presentation_enabled?` and the return from `webui_open`. Verify the render/start/open order and script lifetime. For a launch failure, check the WebUI host diagnostics.
- **`SchemaViolationError` / `IdentityError` at refresh.** The message names the owner, page and cid. A property is outside its bound (string too long, number out of range, unknown enum), a child is in a parent that forbids it, a collection child lacks a key, or two siblings of the same type share a key. `Lich::API.webui_schema(type)` shows the rules.
- **`UnknownEventError`.** The `on:` hash names an event the component does not emit. Use `activate` for button clicks. Look up input events for the specific type.
- **`AmbiguousViewerError`.** Read the originating viewer in the event callback or supply an attached viewer ID for `get` or `set` outside it. A stable input's existing draft can survive refresh.
- **`Dispatcher::ReentryError`.** Move a future or form wait to the script thread. Modal completion can also use `then` with a short continuation.
- **`UnsupportedOperation` from a shim script.** The script uses GTK outside the mapped subset, or requires the native stack. The message names the method; convert that part natively. Calls the shim accepts but can't honor don't raise. Each one is logged once to the Lich debug log, so check there when a GTK call seems to do nothing.
- **Window closes immediately.** The script ended, and its owner's windows closed with it. Scripts used to be kept alive by `Gtk.main`; add an explicit wait released when the window closes, as in the examples above. A shim script that ends right after queueing its window waits for that window on its own (see Step 0). That doesn't apply to a script with exit handlers, or one whose window was already showing when the body ended.
- **"Display update failed" in the window.** The page couldn't render an update. The Lich debug log gets one `WebUI client render failure` line per page per minute, naming the page, its generation, the error class and the renderer script positions. The error's own text stays in the browser console. Include that line when you report the problem.
- **The wrong host opened.** Set `LICH_WEBUI_BROWSER` to the browser application or executable path for script windows. Check the saved Browser path separately for the launcher.
- **Stale windows after a crash.** A forced kill can leave a browser app window and a `%TEMP%\lich-webui-browser-*` profile behind. Close the window; the directory can be deleted.
- **A WebUI payload refusal repeats.** Record the contract version, page, component and action that triggered it. Include the relevant diagnostic, with launch URLs and sensitive values omitted.

### Where to look in the source

These paths also exist on `main` and in v5.26.0, which ship the WebUI code dormant until activation. The behavior this page describes is on the [WebUI branch](https://github.com/elanthia-online/lich-5/tree/ec9347a4c5a61cf827b09566e6f111a01aaecf50/), so read the files there.

- `lib/api/webui.rb`: the public author API (`webui_page`, `webui_adapter`, `webui_start`, `webui_open`, `webui_refresh`, `webui_modal`, `webui_schema`, `webui_terminate_owner`).
- `lib/webui.rb`: module-level helpers including `close`, `callback_queue`, `callback_scheduler`, `before_owner_terminate`.
- `lib/webui/contract/components/*.rb`, `contract/table.rb`, `contract/facilities.rb`, `contract/attributes.rb`: the full property and event lists.
- `lib/webui/tree_builder.rb`: the render DSL (`component`, `collection`, `submit`, facilities).
- `lib/webui/settings_form.rb`, `lib/webui/list_settings_form.rb`: the ready-made forms.
- `lib/common/script_scope/gtk/`: the shim, one file per GTK family.
- [Section 7](#7-hosting-compatibility-policy-and-lifecycle-details) of this page (formerly the branch's `docs/webui-integration.md`) and [`docs/engine/gtk-hardening.md`](https://github.com/elanthia-online/lich-5/blob/ec9347a4c5a61cf827b09566e6f111a01aaecf50/docs/engine/gtk-hardening.md): hosting, compatibility policy and lifecycle.
- `bench/native_webui_smoke.rb`: an interactive macOS/Windows check with a native page and a shim window.

---

## 7. Hosting, compatibility policy and lifecycle details

*This section was the branch's `docs/webui-integration.md`. It is the policy and platform detail behind the guide above.*

### Script ownership and threads

- Keep the owning script alive while its interface is needed. Registration alone does not render or open a window, and reopening an owned page reuses its existing window.
- Do not create a private WebUI server per script, or stop the shared service to close one owner's UI.
- Scripts keep their own calculations, ordering, validation, persistence and Save/Cancel behavior. Viewer drafts and selection belong to each attachment; the authoritative model belongs to the owner. Use submitted values and the originating event's viewer context rather than guessing which browser owns an edit.
- Callbacks and background renders run on a host thread outside the script's own thread group. There, `Script.current` is nil, `fput` and pause context are unavailable, and `echo` loses the script's name and prints "(unknown script)".
- An event can arrive after the page it was sent from has been re-rendered. A checkbox or toggle `change`, or a press of a button that submits nothing, then runs against the current page if its control is still there, even if the control's CID moved. The callback receives the current control. Other stale events are refused, including text, table, drop and submitting-button events, and the browser may retry them against the newer page. In a callback, read your script's current state instead of assuming the page the user saw.
- A callback must not wait for work queued behind itself. Use the owner scheduler for deferred work and asynchronous modal completion instead of blocking the dispatcher.
- Modal viewer presence is checked when the modal opens, and again when the owner's last viewer is lost. A window opened moments earlier counts as no viewer until it attaches, so use `no_viewer: :wait` for a modal raised right after opening its window.
- Owner termination refuses new work, cancels modals and scheduled callbacks, revokes registered files, closes owned windows and unregisters pages. A restarted script is a new owner. Ordinary connection loss can resume for a bounded period; an explicit close is different from a temporary disconnection.

### GTK compatibility shim policy

- The shim is a **temporary migration bridge** for the established, supported script population and tested source versions. It is available only inside script scope.
- **New scripts must use native WebUI.** Updates that introduce unsupported GTK or Builder interfaces require conversion rather than new shim support. Defects in already-supported behavior can still be fixed.
- A converted native script is maintained as native WebUI and does not drive shim expansion.
- There is no fixed retirement date and no ongoing GTK development commitment. Maintainers decide when to retire the shim after usage and issue tracking.
- Opening a window is not proof that a complete script works under the shim; beta usage validates actual operations and persistence.
- The shim's dependency boundary is not a sandbox against arbitrary Ruby or direct native calls.
- Nested `Gtk.queue` submissions join the tail of the owner's queue. Detached threads do not acquire script ownership by calling GTK methods.
- The mirrored DR Repository is unsupported; use EO's Repository implementation.

### Bounded Builder

The Builder mapping translates a supported subset of GTK 3 XML into the same script-owned objects as direct Ruby calls. It supports `add_from_string`, local `add_from_file`, `get_object`/`[]`, `objects`, `builder_name`, subclassing and `connect_signals`. XML does not evaluate Ruby. GTK's own documentation does not establish what the shim supports; check the mapping.

- Loads are transactional: declarations, properties, references and component relationships are checked before any window is published. A failure destroys the candidate widgets and leaves earlier successfully loaded objects intact.
- IDs must be unique, and references must resolve within the current document. Cross-document references into an earlier graph are unsupported.
- Looking up an object the XML never declared (`builder['extra']` or `get_object`) returns `nil`, as GTK does, so an optional lookup such as `builder['extra'] || fallback` works. Each undeclared ID is logged once and no widget is invented. A caller that requires the object must check the result itself. In a running Lich, Lich's `NilClass` extension makes a later call on that `nil` silently do nothing instead of raising `NoMethodError`.
- `Gtk::BuilderError` is raised when a load fails: unsupported or malformed XML, a file that can't be read, a duplicate ID or a reference that doesn't resolve. `connect_signals` also raises it after a successful load when a declared handler is missing or isn't a `Method` or `Proc`.
- An unhandled Builder error escaping `Gtk.queue` closes that owner's UI and requests script termination, so a partly initialized setup can't continue. A rescued direct error does not discard prior objects.

### Hosting and presentation by platform

**macOS** uses an AppKit/WKWebView helper, built locally at startup if missing (including after an update replaces the library directory). Concurrent startups share one build. If the build fails and Chrome or Chromium is installed, Lich shows one notice and continues in that browser in degraded mode, where windows do not stay on top. The failure is remembered in the data directory, so later starts use the browser until the helper sources or toolchain change or that record is deleted. Without such a browser, every start retries the build and a failure is a fatal startup error naming the debug log. The Apple command-line build tools come from the Ruby installation setup. The helper targets macOS 14 or later.

**Windows and Linux** (and macOS in degraded mode) use dedicated browser app windows. Chrome, Edge, Brave and Arc are supported; other browsers are not actively supported. Linux discovery skips snap-packaged Chromium, and an explicit snap path is refused. Windows topmost and opacity use the existing Fiddle/user32 integration, not an additional WebView2 runtime.

- The launcher's saved Browser path applies only to the launcher window. `LICH_WEBUI_BROWSER` selects the browser for both launcher and script windows; an explicit launcher path still wins for the launcher.
- Each page has an owned host with isolated, temporary storage. Closing one page does not close your ordinary browser.
- Native presentation (topmost, opacity and so on) must be requested through the component contract; CSS cannot make an OS-level topmost window.
- Explicit caller geometry takes precedence over saved geometry and defaults. Pages with `configure` handlers, including shim windows, own their geometry policy.
- A Chrome/Edge window reports only its current screen, as source `browser` with `primary` false. A `target: :primary` request against such a viewer falls back to its active screen and reports `fallback: true`.
- In v5.25.1 and later, `lich5-update --beta` first checks that this computer can open the beta's windows. It needs one of these:
  - a valid `LICH_WEBUI_BROWSER`;
  - a browser that discovery finds;
  - on macOS, the Swift compiler from the Xcode Command Line Tools (`xcode-select --install`), so the helper can be built.

  If none of them is available, it refuses the install and changes nothing. A session started with `--no-gui` is warned instead, because the beta replaces the installation that windowed sessions on that computer start from. To install anyway, set `LICH_WEBUI_BROWSER` to the full path of Chrome, Edge, Brave or Arc and restart Lich.
- The shared loopback host authenticates page and WebSocket access. Launch URLs are short-lived credentials: do not persist or log them. Echoing a shim widget prints its class, properties and children, and the WebUI service, server, adapter and compatibility session print only an opaque summary. `YAML.dump` of a page, component or the service writes the same redacted summary that `inspect` prints, and a shim widget's dump shows its session and handles only as redacted summaries, so neither reaches a viewer's resume token or a `password_input` value. Even so, do not log, `pp` or dump WebUI objects in shipped scripts. Registered file access is scoped to the owning page or session. The loopback UI is not a public server or a sandbox for untrusted script code.

### Theme and shared helpers

- Pages follow `Lich.track_dark_mode` (including the startup `--dark-mode` override) unless they request `theme: :light` or `:dark`. Explicit component colors, fonts and dimensions keep their authority.
- `SettingsForm.choice_options` preserves prepared order, duplicates and blank choices. `ListSettingsForm.text_list_spec` passes list mutations through your callbacks.
- `TreeBuilder#setup_footer` combines caller-supplied notice and action rendering; it does not save or close anything. Make the notice wording match what your script actually does.
