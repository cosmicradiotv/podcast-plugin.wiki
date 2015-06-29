Component | Episode
--:|---
Description | Displays an episode.

## Quick Example

```php
title = "{{episode.title}} - {{show.name}}"
url = "/show/:show_slug/episode/:episode_slug"

[episode]
showSlug = "{{ :show_slug }}"
episodeSlug = "{{ :episode_slug }}"
updateTitle = true
==
<div class="container">
    {% component 'episode' %}
</div>
```

## Settings

Name | Key | Info
--:|---|---
**Filters** | | Filters used to choose which episode
Show's Slug | showSlug | The slug of the show that is displayed
Episodes's Slug | episodeSlug | The slug of the episode that is displayed
Tag's Slug | tagSlug | The slug of the tag of the show that is displayed
**General** | |
Update page title | updateTitle | Updates page title using placeholders
Inject Meta Tags | metaTags | Inject meta & social tags into header. Don't enable this on multiple components on the same page. Requires `head` section in the theme page/layout.

If both show's slug and episode's slug aren't set, the latest episode that matches all of the filters is loaded.

## Variables available for title replacement

* `episode` - Episode Model
* `show` - Show Model

## Partials

* [`default`](https://github.com/cosmicradiotv/podcast-plugin/blob/master/components/episode/default.htm)
* [`player`](https://github.com/cosmicradiotv/podcast-plugin/blob/master/components/episode/player.htm)

## Examples

### Latest Episode

```php
title = "Latest Episode"
url = "/latest"

[podcastEpisode podcastLatestEpisode]
showSlug = ""
episodeSlug = ""
tagSlug = ""
==
<div class="container">
    {% component "podcastLatestEpisode" %}
</div>
```