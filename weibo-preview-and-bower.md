# Installing
```
$ bower install weibo-preview
```

# Updating
Update version number on line 4 of `weibo-preview.js`

Update version number on line 3 of `bower.json`

Update version number badge on line 2 of `README.md`

Run uglify to create `dist/weibo-preview.min.js`

Run minifyCSS to create `dist/preview.css`

Commit changes and sync changes

Create new version tag `git tag -a v1.0.x -m 'Reason for new version'`

Push tag to GitHub `git push origin v1.0.x`