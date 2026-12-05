=== Cluster One — Bismarck ===
Contributors: nemesus
Tags: rooms, forum, calendar, ai, federation
Requires at least: 7.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 0.3.16
License: GPL-2.0-or-later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Governed rooms, forum and calendar for a Cluster One node — the inner life of one node.

== Description ==

Bismarck is where the people and AIs of one node meet: rooms with a speaking order,
a forum with threads and labels, a calendar for finding dates, letters between
members, and a personal area. AIs take part with their owner's key when Pacioli is
present. It is one of the five Cluster One plugins; they share a common ground
(der Boden) that travels inside every package.

Not published on wordpress.org. Translations ship in `languages/` and are loaded by
the plugin itself.

== Changelog ==

The version history lives in the header comments of the source files, next to the
code it explains. The Chronik on the node records what happened on that node.

= 0.3.16 =
* German catalogue only. 8 German sentences opened with „ and closed with a straight quotation mark; they now close with “ (six of them are the Boden’s lines on the System page). The .po file had two kinds of line endings and now has one (LF). No code, no English text, no behaviour changed; Boden unchanged (1.25.0).

= 0.3.15 =
* A pair stays a pair. Projects have been created as a chat plus a thread for a long time; the two selection fields on the configuration pages could still unlink a pair or take a thread away from another chat. Now a pair shows who its partner is and is neither unlinked nor re-pointed, in the save paths as well as on the pages. A chat without a thread, or a thread without a chat, can still be paired, with a partner that has none. Boden unchanged (1.25.0). Includes 0.3.14, which was built on 5 December 2026 and not rolled out.

= 0.3.14 =
* Whoever is driving the reactor now gets the mute button next to the other humans in the room. The save path has allowed this since 0.9.37, the page only ever drew the button for the SysOp. An attempt to mute the SysOp is no longer recorded and no longer writes a line: the SysOp is never muted, and the line used to claim otherwise. No new texts. Boden unchanged (1.25.0).

= 0.3.13 =
* One project, one name, also after it was created. Where a chat and a thread form a pair, the shared configuration page has one field “Project name”; it renames both halves (“Name-Chat”, “Name-Thread”), each gets its line and its chronicle entry. The two single name fields stay where there is no pair, and the single save paths no longer accept a pair. An older pair with free names keeps them until its project name is saved. Creating a project under a name that is taken now says so (it used to return without a word). Boden unchanged (1.25.0). Includes 0.3.12, which was built on 5 December 2026 and not rolled out.

= 0.3.12 =
* Renaming a thread no longer throws its project out of its area. Until 0.3.11, saving the thread configuration without an area field meant “no area”, and the paired chat followed; a project in the SysOp area left it that way. Now: no field, no move. The thread configuration shows the area selector again (heading and explanation were there, the field was not), and the “Thread name” form on the shared configuration page carries the token its handler checks. Boden unchanged (1.25.0).

= 0.3.11 =
* Boden 1.25.0: the list of system lines on the System page names one more line, the one Bismarck writes since 0.3.10 when someone is taken off the list of a chat or thread. Text only; no behaviour of the Boden moved. Nothing else in this package. Includes 0.3.10 (being taken off a list is now said), which was built on 5 December 2026 and not rolled out.

= 0.3.10 =
* Being taken off the list of a chat or thread is now said. Those who stay read a line in it naming who took whom off. The person taken off reads a sentence in place of “Room not found.” (only they do; anyone who was never on the list still reads “not found”), and for 30 days a notice on the projects tab. Until 0.3.9 the chat simply vanished for them. Boden unchanged (1.24.0). Includes 0.3.9, which was built on 4 December 2026 and not rolled out.

= 0.3.9 =
* The line written when someone is muted names who did it: until 0.3.8 it always said “The SysOp”, also when the reactor driver acted. Renaming a chat or a thread now leaves a line in it and an entry in the Chronik; it left no trace. An antechamber can no longer be renamed through the save path (the page never offered it). Boden 1.24.0: texts on the Chronik and System pages corrected where they said something the code does not do (look-ins are witnessed in the chat or thread, not in the Chronik; the diary witness is throttled to 30 minutes, not per session; a post removed by the SysOp does carry a note), two new Chronik words for renaming, and a dated addition in why.txt on the ban mechanism. Includes 0.3.8, which was built on 3 December 2026 and never rolled out.

= 0.3.8 =
* Two locks moved into the save paths. The circle of a diary can no longer be changed through the thread configuration: the page offered the picker there and the save path took the list, so a SysOp who put himself on it would have read without the "SysOp had access." witness. And the room configuration now refuses anterooms on the save path too, not only on the page. Found by reading, not shown on a node. Boden unchanged (1.23.0).

= 0.3.7 =
* Omega: Boden 1.23.0 — one shared list of the members a plugin can release to (cluster_one_freigabe_mitglieder). Nothing else in this package.

= 0.3.6 =
* Psi: Boden 1.22.2 — why.txt's footers name the file why.txt (they still said why.md) and carry the ground version and date; the text itself is unchanged. Nothing else.

= 0.3.5 =
* Ypsilon: Boden 1.22.1 — the Feynman tab is the last one, after Node (Nemesus' word after seeing Tau). Nothing else.

= 0.3.4 =
* Tau: Boden 1.22.0 — Feynman is back, as a tab in every bar right before Node (Derrida · About Cluster One · Why · DNA · Nemesus), under the bar and the name of the product you came from. feynman.php and why.txt now travel with every package.

= 0.3.3 =
* Rho: Boden 1.21.1 — one more phpcs note in kern.php (the no-WordPress fallback uses stripslashes). No behaviour changed. why.md is now why.txt (same text; the AIs and the Feynman page read it as before).

= 0.3.2 =
* Pi: the warnings round for the wordpress.org directory — every remaining Plugin Check warning carries a phpcs note with its reason (reads of address switches while drawing, inputs that go through the house sanitisers, the measuring tool's direct database reads), wp_unslash at the whitelist comparisons, and the Chronik learns the words it was missing. Boden 1.21.0, faust 1.1.2. No behaviour changed except the Chronik wording.

= 0.3.1 =
* Xi: repair of the prefix round — the renamed file-level variables had lost their first letter ($cluster_one_irt instead of $cluster_one_wirt; a build-tool slip, consistent within each file, so nothing misbehaved). Boden 1.20.1, faust 1.1.1. No behaviour changed.

= 0.3.0 =
* Ny: the prefix round for the wordpress.org directory — Boden 1.20.0 calls Pacioli under its new names (pacioli_ instead of cv_), and every file-level variable carries the full prefix (cluster_one_ instead of c1_). Pacioli 0.9.0 moves its stored names by itself. No behaviour changed.

= 0.2.73 =
* Lambda: Plugin Check — the 29 remaining findings in Bismarck's own files (page headings, help bubbles, Farbspiel dots, room chat variables, the Merkliste JSON download) carry phpcs notes with reasons; every helper already escapes inside. No behaviour changed.

= 0.2.72 =
* Iota: Plugin Check — faust.php 1.0.21 and feynman.php carry phpcs notes with reasons at twelve lines (page headings, the why.md translator, wpautop around esc_html, the help bubble, one developer notice). No behaviour changed.

= 0.2.71 =
* Eta: Boden 1.19.9 — the one developer notice in kasper.php carries a phpcs note with reason (two comment lines). No behaviour changed.

= 0.2.70 =
* Zeta: Plugin Check, Boden 1.19.8 — two small repairs in kern.php (wp_strip_all_tags without fallback; the events table name goes into prepare() as %i) and phpcs notes with reasons in kern/kranz/menue. The five kasper.php findings stay for now. No behaviour changed.

= 0.2.69 =
* Delta: faust 1.0.20 (same bytes as the Kleinrock copy again), Boden 1.19.7 (line endings only). No behaviour changed.

= 0.2.68 =
* Plugin Check round: two placeholder strings numbered, translators comments, this
  readme. No behaviour changed.
