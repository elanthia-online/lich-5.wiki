# Changing a saved character's frontend

> *Moved from lich-5 `docs/frontends/saved-frontend-editing.md` on 2026-11-17 (lich-5 `main` at `ef9059e`). The code is authoritative; if this page and the code disagree, the code wins and this page needs an update.*

> [!NOTE]
> **Using the WebUI beta?** Everything up to [In the WebUI beta](#in-the-webui-beta) describes the current release's GTK launcher, which is still the launcher in Lich 5.26.0. The WebUI beta replaces that launcher, so its editing, Manual Entry and regression-check steps are different; see [In the WebUI beta](#in-the-webui-beta). Frontend definitions, `frontends.yml` and argument handling are the same in both.

Open **Account Management > Accounts** and expand the account. Edit a character's
**Frontend** cell using its dropdown. The choice saves when the cell edit is
committed; pressing Escape before committing leaves the entry unchanged.
Account headers cannot be edited.
Use the **Frontends** tab to configure an executable, extra arguments, or a custom
frontend before assigning it to a character. Missing desktop clients remain
visible and annotated rather than silently replacing a saved association.

**Manual Entry** shows detected frontends as radio buttons, plus an always-present
**Custom** option. Unavailable clients stay in the configuration surfaces, not
in the Manual Entry choices. Selecting Custom automatically checks **Custom
launch command** and reveals its command and working-directory fields. Custom
requires a nonblank command before Play can authenticate or save an entry.
It uses the historical Wrayth (`stormfront`) protocol identity; this does not
require or execute Wrayth. Detected clients can still use the command checkbox
unless their native adapter disallows it (for example, Saga).

Headless operation remains an explicit CLI choice (`--headless PORT` or
`--detachable-client=PORT`). There is no GUI headless mode or saved listener-port
preference. Selecting Profanity as a saved protocol identity does not silently
create a listener or launch a terminal: configure a custom command for GUI use,
or launch it through the CLI.

Changing the association preserves account credentials, favorite status, and any
per-entry custom launch command and directory. It does not log in or change other
characters. Duplicate destination entries and stale selections are rejected;
refresh the account list if another window changed the entry.
Manual Entry refreshes its saved-entry cache after account changes and again
before saving a quick entry, preserving frontend settings edited in another tab.

Additional arguments preserve literal spaces and empty values. For example,
`--title "" "  keep me  "` supplies three arguments, including an empty title.
The argument editor uses shell-style quoting to express argument boundaries,
including on Windows. Windows launch templates with additional arguments are
split using Windows CRT quoting and passed as an argv list, not POSIX-escaped
text; quote executable paths containing spaces. Additional arguments remain
literal, including quotes, backslashes, `%PATH%`, and shell metacharacters.
Implicit shell operators in that Windows template path are rejected: use a
wrapper executable if shell behavior is intentional. A legacy custom command
without a separate argument list retains its existing execution semantics.
Invalid argument lists
are rejected rather than silently dropping or truncating values. A malformed
argument list loaded from `frontends.yml` leaves the last usable catalog active
and logs a warning; the file is not rewritten.

## Frontend definitions and local settings

Built-in definitions live in `lib/common/frontend/*.rb`; the registry exposes
their identities, capabilities, discovery rules, and launch adapters without
GTK. To add a supported capability, update the registry vocabulary and relevant
definitions. The Frontends tab generates its capability checkboxes from that
vocabulary; adding a checkbox does not itself implement protocol support.

Machine-local overrides live in `DATA_DIR/frontends.yml`, separate from account
credentials in `entry.yaml`. A version-1 example (paths are examples, not defaults):

```yaml
version: 1
builtins:
  stormfront:
    executable: 'C:\Program Files\Wrayth\Wrayth.exe'
    arguments: ['--profile', 'Test profile']
custom:
  local-client:
    label: Local Client
    command: 'client --host=%host% --port=%port% --key=%key%'
    directory: '/path/to/client'
    arguments: ['--title', '']
    capabilities: [xml, streams]
```

For built-ins, `executable` and `arguments` are optional overrides; custom
definitions may also set `directory`. Custom definitions require a unique stable ID, label, and command; IDs must not replace a built-in
name or alias. Built-ins retain their protocol capabilities. Command placeholders
are `%host%`, `%port%`, and `%key%`; never put account passwords in commands.
These settings are trusted executable configuration, not a sandbox. Import only
commands you trust; explicitly launching a shell or batch wrapper carries that
shell's interpretation rules. Saves are atomic and owner-only where supported.
Newer schema versions are not overwritten. Deleting a custom definition does
not rewrite saved character associations; reassign those entries explicitly.

Windows parsing follows [Microsoft's CRT rules](https://learn.microsoft.com/en-us/cpp/c-language/parsing-c-command-line-arguments).
The argument-list handoff uses [Ruby's process API](https://docs.ruby-lang.org/en/master/Process.html).

An unavailable Wrayth entry is not evidence of bad credentials. Its saved frontend
may simply not be installed on this computer. The launcher error now points to
the configuration controls, and OK dismisses the dialog.

The GTK message-box repair uses the return value of `Gtk::Dialog#run`. Current
Ruby-GNOME GTK3 does not yield to a supplied block, so putting `destroy` inside
that block left the dialog visible even after OK. Response and cleanup regression
tests cover OK, Cancel, Yes, No, and an exception from `run`.

## Native GTK regression check

With the project's Ruby/GTK dependencies installed, run:

```sh
xvfb-run -a ruby spec/native/frontend_inline_smoke.rb
```

This standalone test uses a virtual display and temporary synthetic accounts.
It checks selection/commit/cancellation, account expansion, credential preservation,
detected-client radio buttons, and Custom's fallback and field visibility. It neither
authenticates to the game nor accesses saved player accounts. Ordinary RSpec
coverage also exercises a frontend edit followed by another character's Manual
Login save through the production notification and persistence paths.

## In the WebUI beta

> [!WARNING]
> **Not released yet.** WebUI is not part of Lich 5.26.0. The earliest release that can include it is 5.27.0. This section describes the WebUI launcher on Lich 5 branch `webui/p27-beta-hardening` at commit `ec9347a4c5a61cf827b09566e6f111a01aaecf50`, ahead of release. The GTK steps above still apply to the current release.

The WebUI beta replaces the GTK launcher described above. Frontend definitions, `frontends.yml`, argument handling and headless operation are unchanged. What differs:

**Editing a character's frontend.** In the WebUI launcher, open **Account Management > Accounts**, select a character row, and choose **Edit Character**. Change the **Frontend** dropdown and choose **Save Character**. **Back to Accounts** leaves the saved entry unchanged. The Accounts table only displays saved values; you can't edit them inline. Changing the association still preserves account credentials, favorite status, and any per-entry custom launch command and directory.

**Manual Entry** in the WebUI launcher has a **Front end** dropdown backed by the same catalog, where the GTK tab used radio buttons. The dropdown includes configured, detected and unavailable choices. The **Custom launch command** checkbox reveals the command and working-directory fields for the selected frontend; it is not a separate radio choice. Enabling it requires a nonblank command. Native-only adapters such as Saga disable that checkbox. Manual Entry checks frontend availability before Play, including when the checkbox is used. An unavailable choice shows a notice to check its configuration in **Frontends** or choose another front end, rather than silently selecting a different frontend. A configured custom frontend has its own catalog availability rules.

**Duplicates and stale entries.** A missing selected entry is rejected; refresh the account list if another window removed or changed it. Adding a character checks for an existing matching destination. Editing an existing character does not run that duplicate check, so it can create equivalent saved entries; don't rely on the editor to deduplicate. The launcher refreshes its catalog after account changes and preserves existing entry data when saving Manual Entry choices.

**Unavailable Wrayth entry.** As above, this is not evidence of bad credentials. The launcher notice points to the **Frontends** configuration controls.

**Regression checks.** The GTK inline editor, the GTK message boxes and `spec/native/frontend_inline_smoke.rb` are removed in the beta. The WebUI launcher and catalog are covered by:

```sh
rspec spec/lib/common/webui_launcher_redux_spec.rb spec/lib/common/webui_launcher_workflows_spec.rb spec/lib/common/webui_launcher spec/lib/common/frontend_choices_spec.rb
```

These tests isolate authentication, accounts and process launches. They cover character editing, supported-but-unavailable choices, cancellation, catalog updates and launch gating, without authenticating to a live game or reading player accounts. Browser and OS-window acceptance are separate; see [WebUI validation](https://github.com/elanthia-online/lich-5/blob/ec9347a4c5a61cf827b09566e6f111a01aaecf50/spec/README.md#webui-validation) in `spec/README.md`. For script windows, see the [WebUI Script Author Guide](https://github.com/elanthia-online/lich-5/wiki/WebUI-Script-Author-Guide).
