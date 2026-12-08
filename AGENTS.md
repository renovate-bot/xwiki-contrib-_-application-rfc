# AGENTS.md

Guidance for AI coding agents working in this repository. Human contributors: see `README.md`.

## What this is

The RFC Application for XWiki (`org.xwiki.contrib:application-rfc`): a XAR extension to write documents modelled on IETF RFCs (number, category, status, abstract, content, "obsoletes" and "updates" relations). It is a pure XAR: wiki pages with Velocity scripts, no Java module, no automated tests yet.

- Issue tracker: https://jira.xwiki.org/projects/RFC (key `RFC`), not GitHub Issues.
- Baseline: the parent POM version in `pom.xml` gives the minimum XWiki version (an LTS). Use only APIs and macros available in that version.

## Layout

```
pom.xml                                   parent POM (contrib parent-platform)
application-rfc-ui/pom.xml                the XAR module; declares every macro, script service and XClass the pages use
application-rfc-ui/src/main/resources/
  RFC/WebHome.xml                         home: create button, views with counts, Live Data listing (the only visible page)
  RFC/ApplicationsPanelEntry.xml          entry in the Applications panel (UI extension)
  RFC/Code/WebHome.xml                    index of the technical pages
  RFC/Code/RFCClass.xml                   the XClass, bound to the sheet
  RFC/Code/RFCSheet.xml                   the single sheet: view (in-place editing) and inline edit form
  RFC/Code/RFCTemplate.xml                template page holding a default RFC object
  RFC/Code/RFCTemplateProvider.xml        makes "RFC" a page type in the create dialog
  RFC/Code/RFCTranslations.xml            English translations (wiki scope)
  RFC/Code/RFCTranslations.fr.xml         French translations
  RFC/Code/RFCMaintenance.xml             admin-only: closes the drafts nobody edited for two years
  RFC/Code/RFCMigration.xml               admin-only: migrates the data of version 1.x (class `RFCCode.RFCClass`)
```

An RFC is a page under `RFC` holding one `RFC.Code.RFCClass` object; its title and content are the page's own.

## Build and checks

```
mvn -B -ntp xar:format -pl application-rfc-ui     # after hand-editing any page XML
mvn -B -ntp clean verify -Pquality                # builds the XAR and runs xar:verify
```

The build only checks the form of the XML. A page that builds can still render empty or wrong, so every change to a script must be tried on a running XWiki: home page (each view), an RFC in view mode, in-place editing of a property, the inline edit form, the create dialog, and the maintenance and migration pages as an administrator. If the untracked `scripts/` directory is present, `scripts/README.md` describes the deploy and smoke-test helpers.

## Data model

| Property | Type | Notes |
|---|---|---|
| `rfcTitle`, `content` | computed (App Within Minutes pseudo-fields) | edit the page title and content; this is why the module depends on `xwiki-platform-appwithinminutes-ui` |
| `number` | integer | proposed by the sheet when the edit form opens and the field is empty; uniqueness is not enforced, the sheet warns about duplicates |
| `category` | static list | `informational`, `experimental`, `bcp` |
| `status` | static list with a custom display | `draft`, `proposed`, `final`, `rejected`, `obsolete`; shown as a coloured label. The listing shows what this display outputs, so check the listing after any change to it |
| `abstract` | plain text | never rendered as wiki syntax |
| `obsoletes`, `updates` | page lists (relational storage) | the reverse relations ("obsoleted by", "updated by") are computed by the sheet with a query |
| `additionalAuthors` | user list | the main author is the page creator |

Status semantics the code relies on:

- The "Active" view lists `status = final`. The status is stored, not derived: an RFC can be obsolete without any RFC replacing it.
- A relation is effective only when the RFC declaring it is accepted (`final`, or `obsolete` since then). A draft or proposed RFC only announces it; a rejected one is ignored.
- Nothing changes a status automatically (that would take an event listener, so a Java module or programming right). When an accepted RFC obsoletes an RFC that is still `draft`, `proposed` or `final`, the sheet offers the editors a button: on the obsoleted page to mark it as obsolete, and on the obsoleting page to mark every RFC it obsoletes.
- The sheet tells who obsoletes or updates an RFC in the messages at the top of the page, not in the metadata list.

## Rules that are easy to break

- **The class is defined twice.** `RFCTemplate.xml` embeds a full copy of the class definition under its object. Any change to a property in `RFCClass.xml` must be repeated there.
- **Objects embed full class definitions.** When adding an object to a page XML, copy the complete `<class>` block (with `classType` for every property) from the class page. The compact form imports list properties as broken strings without any error.
- **Never write a macro's own opening marker inside its content**, not even in a comment or a string (for example the velocity macro's marker inside a velocity block). The parser nests it and the page renders empty, silently. Describe it in words.
- **Leave an empty line before every message macro (info, warning, error, success) and before a block of HTML.** Without it the wiki parser takes the macro for a part of a paragraph and displays it inline: a highlighted piece of text, and anything block-level inside it (a list, a form, a second paragraph) falls out of the box. One empty line only: two produce an extra gap. The rendered page shows the difference: a block message is a `div` with the class `box`, an inline one a `span`.
- **Never loop with `#foreach ($macro.x in ...)`.** Velocity binds `$macro` itself; the body silently sees nothing. Use a plain loop variable.
- **Escaping.** Inside an HTML macro, everything goes through `$escapetool.xml()`. HTML that carries user-controlled text (titles, user names, error messages) and lands in a wiki-syntax context goes through the `displaySafeHTML` macro, which also neutralizes macro markers. Translations in wiki context use the translation macro, never `$services.localization.render()` output written straight into wiki syntax. Pass numbers to it with `parameters="$number"`: its `scriptParameters` option only exists from 17.10.9, above the baseline.
- **Queries run without programming right.** Use short-form XWQL (`from doc.object(...) as rfc where ...`) that selects page names, then load the pages; `.count()` works on those. Do not select property values or write full HQL. Add `doc.translation = 0`, or a translated page matches once per language.
- **The Live Data listing filters only on displayed properties.** A filter on a property that is not in the `properties` parameter of the macro is silently ignored (the `liveTable` source builds its query from that list).
- **State changes** (maintenance, migration, "mark as obsolete") are POST-only, check the CSRF token, wrap each save in `#try`, and report the pages that could not be saved instead of failing.
- **The two-year delay for stale drafts** is set in both `RFC/WebHome.xml` and `RFC/Code/RFCMaintenance.xml` (`$staleAfterYears`). Change both.

## Rights

Every page sets `enforceRequiredRights` and declares the least it needs: `script` for pages with Velocity, `wiki_admin` for the translations and the panel entry. No page needs programming right; keep it that way (this rules out Groovy and scheduler jobs). RFC pages created from the template enforce required rights too, so a script macro in an RFC runs only if an administrator declares the right on that page. Because the scripts have no programming right, `$doc.save()` saves with the script author as effective author; the current user is recorded as the original author.

## Translations

Every user-visible string is a key in `RFCTranslations.xml`: `rfc.<area>.<name>` for the pages, `RFC.Code.RFCClass_<property>[_<value>]` for the class. Double an apostrophe (`''`) only in values that take `{0}`-style parameters. There is no Weblate component yet, so the French file is kept in sync by hand; once the project is on Weblate, change the English file only.

## Conventions

XWiki organisation rules apply: lines of at most 120 characters in scripts, LGPL header on every file, page `<version>` stays `1.1`, comments describe the code as it is now (no history, no issue or PR links), commit messages start with the JIRA key and the issue title (`[Misc]` only for trivial changes). Do not add a page without declaring its type in the XAR plugin configuration when it is not a hidden technical page.
