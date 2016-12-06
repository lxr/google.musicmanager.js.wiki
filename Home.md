This wiki serves as the API reference for the development version of
google.musicmanager.js. To peruse the documentation for stable releases,
clone the wiki locally; it lacks a neat web interface, but the page
sources have been kept reasonably human-readable.

The wiki contains one page per exported top-level identifier in the
`google.musicmanager` namespace installed by the library, plus
[[Operation]], which is an internal class crucial to the library's
operation. For readers just familiarizing themselves with the library,
starting from the [[Client]] class is best.

To avoid cluttering the page sources, the wiki uses a convention for
links that may appear distracting at first: class and namespace members
are separated from their parents by a hash sign (as in
[[Operation#start]]), as this lets the wiki autolink them as URL
fragment identifiers. Global JavaScript objects referenced in the
documentation are linked through a separate [[window]] page (as in
[[window#XMLHttpRequest]]), as constant links to external sites would
clutter the page sources with long URLs.
