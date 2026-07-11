# Wikimania 2026 fediwall

[Wikimania 2026](https://wikimania.wikimedia.org/wiki/2026:Wikimania) is happening from 21-25 July in Paris.
After a [question by @ainali](https://social.coop/@ainali/116888911396795437), the awesome open source 
[fediwall software by @defnull](https://github.com/defnull/fediwall), and a tip by fellow
[Scholia](https://qlever.scholia.wiki/) developer Moritz, we now have [this #wikimania wall](https://wikimaniawall.toolforge.org/).

## Toolforge

The setup takes advantage of the [static webpage hosting on Toolforge](https://wikitech.wikimedia.org/wiki/Help:Toolforge/My_first_static_tool)
and the precompiled fediwall software:

```shell
become wikimaniawall
toolforge build start https://github.com/egonw/wikimania2026-static.git
toolforge webservice buildservice start --mount=none
```

It uses [this custom config file](https://github.com/egonw/wikimania2026-static/blob/main/html/wall-config.json),
which lists which external fediverse servers are called to find posts with the given hashtags.
