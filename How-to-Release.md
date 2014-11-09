Build
-----

1. Bump version and build number.
2. Archive in Xcode to generate `Allkdic.app`.
3. Zip `Allkdic.app` and rename it `Allkdic-X.Y.Z.app.zip`.

Update appcast.xml
------------------

1. Sign update with `sign_update.rb to generate hash.
2. Update `appcast.xml`.


Alpha test
----------

1. Upload `Allkdic.X.Y.Z.app.zip` to Dropbox.
2. Update [`allkdic-appcast.xml`](https://gist.github.com/devxoul/27283964b93c5150fb81) in Gist.
3. Download old version of Allkdic then change feed URL into Gist version.
4. Launch old version app and check for update.

Draft a new release
-------------------

1. Drat a new release in GitHub repository and upload `Allkdic.X.Y.Z.app.zip`.
2. Commit changes and add tag.
3. Push it to master, and publish release quickly.
