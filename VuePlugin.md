## Model
```
created_at (DateTime)
updated_at (DateTime)
name (String)
description (String)
npm_package_name (String)
repo_url (String)
repo_readme (String) - Readme in markdown
repo_license_name (String) - Name of the license code is published under (if available)
repo_num_open_issues (Integer) - Number of open issues
tags (String[])
has_demo (Boolean)
has_meaningful_tests (Boolean)
has_example_code (Boolean)
has_api_documented (Boolean)
has_ci (Boolean)
last_release_date (DateTime)
last_release_tag_name (String)
num_commits_recently (Integer) - Commit count for last 30 days
num_contributors (Integer)
num_downloads_recently (Integer) - Download count for last 30 days
downloads_per_day_recently (Array) - Array of counts of downloads each day in the last 30 days
num_stars (Integer)
score (Decimal)
```

## Retrieve a list of vue plugins [GET /vue_plugins/]

### URL Parameters
- `search`: Filters by the name and description
- `page`: The page to retrieve for pagination
- `tags`: Comma separated list of tags to filter on

### Request
Headers:
```
Accept: application/json
```

### Response [200]
Headers:
```
Content-Type: application/json
```

Body:
```
{
    "count": 30,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 29,
            "tags": [
                "Framework",
                "UI"
            ],
            "has_demo": true,
            "has_meaningful_tests": true,
            "has_example_code": true,
            "has_api_documented": true,
            "has_ci": true,
            "score": 0.0,
            "created_at": "2019-07-15T21:16:32.393224Z",
            "updated_at": "2019-08-23T16:01:36.723645Z",
            "name": "bootstrap-vue",
            "description": "BootstrapVue, with over 40 plugins and more than 80 custom components, provides one of the most comprehensive implementations of Bootstrap v4 components and grid system for Vue.js. With extensive and automated WAI-ARIA accessibility markup.",
            "npm_package_name": "bootstrap-vue",
            "repo_url": "https://github.com/bootstrap-vue/bootstrap-vue",
            "last_release_date": "2018-01-23",
            "num_commits_recently": 341,
            "num_contributors": 228,
            "num_downloads_recently": 585058,
            "num_stars": 9785
        },
        {
            "id": 28,
            "tags": [
                "UI Utility",
                "UI Layout"
            ],
            "has_demo": true,
            "has_meaningful_tests": true,
            "has_example_code": true,
            "has_api_documented": true,
            "has_ci": true,
            "score": 0.0,
            "created_at": "2019-07-15T20:02:59.079703Z",
            "updated_at": "2019-08-23T16:01:13.204195Z",
            "name": "portal-vue",
            "description": "A feature-rich Portal Plugin for Vuejs, for rendering DOM outside of a component, anywhere our app or the entire document.",
            "npm_package_name": "portal-vue",
            "repo_url": "https://github.com/linusborg/portal-vue",
            "last_release_date": "2019-08-01",
            "num_commits_recently": 13,
            "num_contributors": 23,
            "num_downloads_recently": 531475,
            "num_stars": 2019
        },
  ...
  ]
}
```

## Retrieve a vue plugin [GET /vue_plugins/:id]

### Request
Headers:
```
Accept: application/json
```

### Response [200]
Headers:
```
Content-Type: application/json
```

Body:
```
{
    "id": 30,
    "tags": [
        "UI Utility",
        "Lazy Loading"
    ],
    "has_demo": true,
    "has_meaningful_tests": true,
    "has_example_code": true,
    "has_api_documented": true,
    "has_ci": true,
    "score": 0.0,
    "created_at": "2019-07-15T21:18:37.479853Z",
    "updated_at": "2019-08-23T16:01:37.688168Z",
    "name": "vue-lazyload",
    "description": "A Vue.js plugin for lazyload your Image or Component in your application.",
    "npm_package_name": "vue-lazyload",
    "repo_url": "https://github.com/hilongjw/vue-lazyload",
    "last_release_date": "2018-06-04",
    "num_commits_recently": 14,
    "num_contributors": 38,
    "num_downloads_recently": 202332,
    "num_stars": 5322
}
```