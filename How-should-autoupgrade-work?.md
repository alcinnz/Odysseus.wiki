Autoupgrade is a vital for keeping what Odysseus will have for extensions compatible with the network services they relay on. Sure this could be seen as a universal backdoor, but by keeping it declarative and non-programmable concerned surfers can still see any potential backdoors in it's code.

To implement this at it's most basic we can wrap a session with a [cache](https://valadoc.org/libsoup-2.4/Soup.Cache.html) with [infinite storage](https://valadoc.org/glib-2.0/uint.MAX.html). For more efficiency for larger files, [GGit](https://valadoc.org/ggit-1.0/Ggit.html) can be useful. This'll probably require a higher level wrapper that can fetch particular files from a Git repository.

To download a git file using GGit:

1. Clone or CD into the [repo](https://valadoc.org/ggit-1.0/Ggit.Repository.html)
2. [Fetch](https://valadoc.org/ggit-1.0/Ggit.Remote.download.html) the [remote](https://valadoc.org/ggit-1.0/Ggit.Repository.lookup_remote.html) master (or other branch).
3. [Get](https://valadoc.org/ggit-1.0/Ggit.Remote.list.html) it's "[oid](https://valadoc.org/ggit-1.0/Ggit.RemoteHead.get_local_oid.html)".
4. [Get the commit](https://valadoc.org/ggit-1.0/Ggit.Repository.lookup_commit.html) corresponding to that Oid.
5. Get the commit's [tree](https://valadoc.org/ggit-1.0/Ggit.Repository.lookup_commit.html).
6. Load the [filepath](https://valadoc.org/ggit-1.0/Ggit.Tree.get_by_path.html) within that tree.
7. Lookup the [blob](https://valadoc.org/ggit-1.0/Ggit.Repository.lookup_blob.html)
8. Finally [read](https://valadoc.org/ggit-1.0/Ggit.Blob.get_raw_content.html) the file's contents!

While that'll take some effort, it may be worth it to some services (like [Better](https://better.fyi/)) to be able to send us just the changes since last time.

---

For more complex cases where we decode the data and hand it WebKit, we can drop down to the libsoup [message level](https://valadoc.org/libsoup-2.4/Soup.Message.html) in order to capture the [caching headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Expires) and [queue up](https://valadoc.org/glib-2.0/GLib.Timeout.html) a redownload/reparse.

## Privacy Measures
In the short-term I'll just download recommendation databases once and never update them, whilst hosting them on GitHub. Considering that these'll just be used in the short-term to fill out the topsites this'll be a good compromise for the sake of privacy. If they want more up-to-date info they can visit the website.

However in the longer-term I'll want to move hosting to [IPFS](https://ipfs.io/) for strong & no-compromise (for the simple case of autoupdating clientside data) privacy protections, whilst enabling unique yet useful browser features like "share a link to this (potentially internal) page exactly as I saw it". An issue for this will be opened once I've implemented autofetch of recommendations. [The privacy of IPFS is that it only tells practically random computers what you may have been interested, but even then you may have fetched those pages on behalf of someone else so it's not much of an indication.]

It may also be interesting to harvest userscripts, userstyles, content blockers, etc from other sites and host it on IPFS to improve privacy and discoverability. Though as always I'd want to implement this in a way that adds as little to Odysseus's UI as possible.