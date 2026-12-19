# Rain Rehearsal

![Rain Rehearsal cover showing two clouds and a gardener on a rooftop puzzle grid](thumbnails/github-social.png)

Draw a cloud's route, then guide a gardener through the rain it leaves behind. Every move or wait advances the clouds one turn. Water every garden and reach shelter to finish the rooftop.

Rain fills buckets that lift matching bridges for three turns. It also floods low tiles for one turn, so a good route depends on when the rain falls as much as where it lands. The game has eight rooftops. The final two give you two clouds to coordinate.

## Play locally

Open [`index.html`](index.html) in a browser. All game code, visuals, and levels are in that file. There is no installation or build step. Completed rooftops are saved in your browser.

## How to play

1. In **Draw the rain**, move the cloud through the grid. The cloud rains on the tile where it lands. **Wait** adds a rain step on its current tile.
2. Select **Start walk** to guide the gardener while the cloud replays your route. Dashed outlines mark where rain falls on the next turn.
3. Water all the gardens and get the gardener to shelter. Use **Rewind** to step back as often as you like, or **Edit rain** to go back and change the cloud route.

| Action | Controls |
| --- | --- |
| Move | Tap or click an adjacent tile, use the direction buttons, or press an arrow key |
| Wait | Tap your current tile, select **Wait**, or press Space with the grid focused |
| Undo or rewind | Select **Undo step** or **Rewind**, or press Z |

## Publish on GitHub Pages

1. Add `index.html` to the top level of your repository. Add this README and the `thumbnails/` folder if you want the cover art and instructions to appear on GitHub.
2. In the repository, open **Settings → Pages** and choose **Deploy from a branch**.
3. Select `main` and `/(root)`, then save. GitHub shows the published URL on the Pages settings screen.

See the [GitHub Pages setup guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Thumbnails

| Image | Dimensions | Use |
| --- | --- | --- |
| [GitHub social preview](thumbnails/github-social.png) | 1280 × 640 | GitHub repository link previews |
| [Landscape](thumbnails/landscape.png) | 1280 × 720 | Game listings and landscape cards |
| [Square](thumbnails/square.png) | 1080 × 1080 | Square cards |
| [Portrait](thumbnails/portrait.png) | 1000 × 1400 | Portrait cards |

To set the image shown when people share the repository, upload `thumbnails/github-social.png` under **Settings → Social preview**. See [GitHub's social preview guide](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview).
