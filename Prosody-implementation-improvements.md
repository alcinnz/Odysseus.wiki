* `Odysseus.Templating.Data.indent` can be replaced with `GLib.string.replace`.
* `Odysseus.Templating.Expression` reports an option to use `(`, which is no longer supported.
* `Odysseus.Templating.Loader`'s cache may grow, which is an extremely minor yet unnecessary performance hit.
* {% ifchanged %} can id template executions by their writer for minor reliability performance.
* {% templatetag %} can move more to compilation time and yield Echo nodes.
* [odysseus:home](odysseus:home) could use better autoescaping of SQL strings within translation. For this add |trans.

The latter requires adjusting the escaping syntax of the strings, which can be done with `.decode('unicode_escape')` & some subs to use {% templatetag %}. From everything would work as per normal.