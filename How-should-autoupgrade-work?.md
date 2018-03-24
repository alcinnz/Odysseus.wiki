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
To make things easy early-on I'll fetch things over HTTP(S), and host any of my own stuff on GitHub Pages. That way I don't get the analytics, and the only incentive GitHub (though while it does provide caching headers, it would be a win to find a way to increase their values) has is to ask me stop putting this server-load on them. Not that it should be a large load yet anyways.

However what I'd really like to do is to host any of my stuff on [IPFS](https://ipfs.io/) so practically no one (that is essentially random peers) will get to know what extensions you've updated and when. And it'd be nice to federate userscripts, userstyles, content blockers, etc into my own extension center so I can encourage others to use IPFS as well. But to make the most of that I'd want to integrate IPFS, and as such when I start to implement this I'll open an issue for the integration of IPFS (besides IPFS will help me offer rare but useful browser features).