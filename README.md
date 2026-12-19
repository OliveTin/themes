# OliveTin Themes

You can browse all the themes at https://olivetin.app/themes/

## Install a theme

To understand how to install a theme; https://docs.olivetin.app/themes.html

## Contribute a Theme

Fork this repository, create a content/posts/your-theme/index.md for your theme. PR back.

### Themes in a folder of a larger repository

If your theme lives in a folder of a bigger repository, rather than in a repository of its own, add `GitSubdirectory` to the front matter, with the folder's path inside the repository. The folder must contain `theme.css`.

```yaml
GitHubRepo: https://github.com/jamesread/picocrank
GitSubdirectory: supplemental-themes/gruvbox-dark-light
```

The theme's page then shows the Git Repository URL as `https://github.com/jamesread/picocrank.git#supplemental-themes/gruvbox-dark-light`, which `olivetin-get-theme` understands, and links to the folder and its `theme.css` instead of a ZIP of the whole repository.
