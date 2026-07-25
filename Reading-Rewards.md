# Reading: rewards and unlocks

ごほうび一覧 — what this card owns and what it has not unlocked yet, in five catalogues. These
pages matter more than their name suggests: **they are the only place that says what a write is
allowed to set.** Before setting a title or a costume, this is where you check the target is
actually owned.

## The pages

`reward_top.php` is a menu of five categories:

| URL | Catalogue |
|---|---|
| `reward_kisekae.php` | Costumes, in the same five slots as the [My Don page](Reading-Profile-and-MyDon): きぐるみ / あたま / からだ / メイク / ぷちキャラ |
| `reward_title.php` | Titles, plus a second tab for title parts (~320 KB — the largest page on the site) |
| `reward_song.php` | Songs |
| `reward_tone.php` | Drum tones (the `default_tone_setting` values in [settings](Writing-Settings)) |
| `reward_ura.php` | Hidden ura charts |

None carries `_tckt`; all are read-only.

The costume catalogue is per slot: `reward_kisekae.php?type=1…5`, matching the five costume slots.

## What a row looks like

Each row is an icon, the item name, **how you got it or how to get it**, and — if you own it — a
clear badge:

```html
<li class="clearfix">
  <img class="rewardicon" src="imgsrc_kisekae.php?cos=36&type=1">      <!-- owned: the item id -->
  <span class="rewardtext">きせかえ(きぐるみ)「段位道場」<br>きせかえゲットだドン！</span>
  <img src="image/sp/640/icon_clear_640.png" class="rewardgeticon">    <!-- owned: the badge -->
</li>
<li class="clearfix">
  <img class="rewardicon" src="image/sp/640/cos_icon_non_640.png">     <!-- not owned: a silhouette -->
  <span class="rewardtext">きせかえ(きぐるみ)「かいぞく」<br>「釣りスピリッツ ワンダー × 太鼓の達人 コラボ」でゲットできるドン！</span>
</li>
```

So ownership has **two** reliable markers — the `rewardgeticon` badge (`icon_clear_640.png`), and
the `rewardicon` src carrying `cos=<id>`. Prose (`…ゲットだドン！`) agrees with both but is the
weakest of the three.

**The item id is only exposed for items you own.** A locked row's icon is the generic
`cos_icon_non_640.png` silhouette, so a locked item can be listed by name but not by id. That is
enough for the job the catalogue has here: validating that a write's target is owned.

**Costumes are the only catalogue that carries ids.** The other four are name-and-prose only:

| Catalogue | Rows on the verified account | Item id in the markup | Row icon |
|---|---|---|---|
| `reward_kisekae.php?type=1…5` | 45 in slot 1 (35 owned, 10 locked) | `cos=<id>` when owned | per-item art |
| `reward_title.php` | 227 owned | none | — |
| `reward_song.php` | 116, all owned | none | generic `icon_new_song_640.png` |
| `reward_tone.php` | 9, all owned | none | generic `icon_news_neiro_640.png` |
| `reward_ura.php` | 11, all owned | none | generic `icon_ura_reward_640.png` |

For titles, use the per-account `<select>` on [the title edit page](Writing-Titles-and-Name) as the
id source; the two agree — 227 owned titles, and the select's 229 options are those 227 plus
"choose a title" and "remove title". For songs, tones and ura charts there is no id anywhere on
these pages, so ownership can only be matched by name against the
[song catalogue](Reading-Score-List).

Every row on those three catalogues was owned on this account, so what a locked row looks like there
is still unseen.

## For this project

- **Write validation lives here.** [Writing data](Writing-Data) requires that a title is owned and a
  costume unlocked before any POST. The edit forms list options, but the reward pages are what say
  what is legitimately yours.
- **Also the art inventory.** The costume and title catalogues enumerate the assets a GUI would
  render, with names — a natural source for the asset cache.
- They are large and change rarely: fetch them seldom, cache hard, and give them a long TTL in
  `sync_state`.

Open questions about this page are collected in [To be verified](To-Be-Verified).

## Screenshot

![Rewards page](images/rewards.png)

*`reward_kisekae.php`. An owned row carries the item id in its icon `src` and a clear badge; a locked
row is a silhouette with no id.*
