# Reading: rewards and unlocks

ごほうび一覧 — what this card owns and what it has not unlocked yet, in five catalogues. These
pages matter more than their name suggests: **they are the only place that says what a write is
allowed to set.** Before setting a title or a costume, this is where you check the target is
actually owned.

## The pages (Verified 2026-07-25)

`reward_top.php` is a menu of five categories:

| URL | Catalogue |
|---|---|
| `reward_kisekae.php` | Costumes, in the same five slots as the [My Don page](Reading-Profile-and-MyDon): きぐるみ / あたま / からだ / メイク / ぷちキャラ |
| `reward_title.php` | Titles, plus a second tab for title parts (~320 KB — the largest page on the site) |
| `reward_song.php` | Songs |
| `reward_tone.php` | Drum tones (the `default_tone_setting` values in [settings](Writing-Settings)) |
| `reward_ura.php` | Hidden ura charts |

None carries `_tckt`; all are read-only.

## What a row looks like

Each row is the item name plus **how you got it or how to get it**:

```
きせかえ(きぐるみ)「段位道場」        きせかえゲットだドン！          ← owned
きせかえ(きぐるみ)「かいぞく」        「釣りスピリッツ ワンダー × 太鼓の達人 コラボ」でゲットできるドン！   ← not owned, and how
隠し裏譜面「LOVE戦!!」               隠し裏譜面ゲットだドン！        ← owned
```

So ownership is expressed in **prose**, not a flag: `…ゲットだドン！` means you have it, anything
else is the acquisition condition. A parser has to key on that phrase.

**To confirm:** whether every category uses exactly the same "got it" wording, and whether the item
id (the value a write posts) appears in the markup or only the display name. If only the name is
there, the ownership check has to join on name against the edit page's `<select>` options.

## For this project

- **Write validation lives here.** [Writing data](Writing-Data) requires that a title is owned and a
  costume unlocked before any POST. The edit forms list options, but the reward pages are what say
  what is legitimately yours.
- **Also the art inventory.** The costume and title catalogues enumerate the assets a GUI would
  render, with names — a natural source for the asset cache.
- They are large and change rarely: fetch them seldom, cache hard, and give them a long TTL in
  `sync_state`.
