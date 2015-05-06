Component | Episode
--:|---
Description | Displays an episode.

## Example page
```
title = "{{episode.title}} - {{show.name}}"
url = "/show/:show_slug/episode/:episode_slug"

[episode]
showSlug = "{{ :show_slug }}"
episodeSlug = "{{ :episode_slug }}"
updateTitle = "1"
==
<div class="container">
    {% component 'episode' %}
</div>
```

## Settings

Name | Key | Info
--:|---|---
Show's Slug | showSlug | The slug of the show that is displayed
Episodes's Slug | episodeSlug | The slug of the episodes that is displayed
Update page title | updateTitle | Updates page title using placeholders

## Variables available for title replacement

* `episode` - Episode Model
* `show` - Show Model

## Partials

* [`default`](https://github.com/cosmicradiotv/podcast-plugin/blob/master/components/episode/default.htm)
* [`player`](https://github.com/cosmicradiotv/podcast-plugin/blob/master/components/episode/player.htm)