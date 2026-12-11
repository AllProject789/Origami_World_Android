[README.md](https://github.com/user-attachments/files/36210977/README.md)
# Origami_World_Android# Origami World – app data

Everything the Origami World Android app shows comes from this repo. The app downloads the
JSON files in `data/` every time it starts, so **editing a JSON here changes the app**: add an
item and it appears, remove it and it disappears. No app update is needed.

- The app reads the files from `main` at
  `https://raw.githubusercontent.com/AllProject789/Origami_World_Android/main/`.
- Changes reach users on their **next app start**. GitHub can take up to about 5 minutes to serve a
  changed file.
- If a file has a JSON mistake, the app ignores it and keeps the previous version, so a typo never
  breaks the app. Check your JSON (for example with https://jsonlint.com) before committing.
- The app also has a built-in copy of all data, used offline on a first start.

## Folders

| Folder | What |
|---|---|
| `data/` | All content and settings, one JSON file each (see below). |
| `media/` | Every image and video. The paths in the JSON are relative to this folder: `"image": "images/product/penguin_1.webp"` means `media/images/product/penguin_1.webp`. |

## Data files

| File | What it controls |
|---|---|
| `data_item_origami.json` | Origami models (list on the Origami screen, Discover, search). |
| `data_item_kirigami.json` | Kirigami models. |
| `data_item_3d_origami.json` | 3D origami models. |
| `data_item_money_fold.json` | Money fold models. |
| `data_item_fold_draw.json` | Paper craft / Fold & Draw models. |
| `product_detail_origami.json` (and `_kirigami`, `_3d_origami`, `_money_fold`, `_fold_draw`) | The steps of each model. |
| `data_origami.json`, `data_kirigami.json`, `data_category_*.json` | Categories (tabs) and their names in every language. |
| `data_item.json` | Model names in every language (`name` = the item's `name`). |
| `data_reels.json` | Reels. |
| `data_level_origami.json`, `data_suggest_origami.json` | Game levels and their hint solutions. |
| `data_paper_origami.json` | Papers in the game / shop. |
| `data_top_search.json` | Top searches. |
| `gift_codes.json`, `gift_code_rewards.json` | Gift codes. |
| `paywall_config.json`, `flash_deal_config.json`, `unlock_video_config.json` | Premium screen and offers. |
| `splash_reviews.json` | Reviews on the start screen. |
| `remote_config_defaults.json` | On/off switches and numbers, e.g. `show_gift_code`, `show_cmp`, `apply_subscription`, `initial_hint_count`, `reward_hint_count`. |
| `ads_config*.json` | Ad settings (for the ads SDK). |

## Common edits

### Add a model (example: origami)

1. Upload its pictures to `media/images/product/` (and its video to `media/Template_V1/video/` if it has one).
2. Add the item to `data/data_item_origami.json`. Use a new `id` that no other origami item has:

   ```json
   {"id": 200, "categoryId": 14, "name": "my_crane", "image": "images/product/my_crane_10.webp",
    "hasVideo": true, "showReward": false, "isPremium": false, "order": 1}
   ```
   - `categoryId`: the category it belongs to (see `data_origami.json`).
   - `showReward: true` locks it behind a rewarded ad, `isPremium: true` behind premium.
   - `order`: position in the list.
3. Add its steps to `data/product_detail_origami.json`, one entry per step, with `productId` = the item's `id`:

   ```json
   {"productId": 200, "id": 20001, "stepNumber": 1, "image": "images/product/my_crane_1.webp",
    "videoUrl": "Template_V1/video/my_crane.mp4", "startTimeMs": 0, "endTimeMs": 12000}
   ```
   `startTimeMs` / `endTimeMs` cut the part of the video shown for that step.
4. Add its translated names to `data/data_item.json` (`"name": "my_crane"`, then `en`, `vi`, `es` …).

### Remove a model

Delete its entry from `data_item_*.json` (its steps in `product_detail_*.json` can stay or be deleted).

### Change a picture or video

Upload it with a **new file name** and change the path in the JSON. Pictures and videos already
built into the app are used from the app first, so replacing a file under the same name will not
show up for users who have that file built in.

### Turn a feature on or off

Edit `data/remote_config_defaults.json`, e.g. `"show_gift_code": false` hides the gift code row in Settings.
