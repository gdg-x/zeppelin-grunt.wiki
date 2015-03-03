File: `_config.yml`

#### Site settings
```
baseurl: ""
url: ""
```
`baseurl: ""` aka *project name - when you host your website on GitHub Pages baseurl should be the same as your project name, in other cases it should be empty. [Learn more deploying with custom domain](http://jekyllrb.com/docs/github-pages/).

`url: ""` - use this pattern: `http://[username].github.io` 


#### i18n
```
languages: ["en", "uk"]
exclude_from_localizations: ["js", "img", "css"]
```
Project uses [jekyll-multiple-languages-plugin](https://github.com/screeninteraction/jekyll-multiple-languages-plugin).

The first language in the array will be the default language, English, Ukrainian will be added into separate subfolders.

To avoid redundancy, it is possible to exclude files and folders from beeing copied to the localization folders. 

```yaml
exclude_from_localizations: ["javascript", "images", "css"]
```
In code these specific files shoule be referenced via `baseurl_root`. E.g.

```
<link rel="stylesheet" href="{{ "/css/bootstrap.css" | prepend: site.baseurl_root }}"/>
```
 