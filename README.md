# JX: gawing Android app

## 1. I-upload sa GitHub
I-unzip, i-upload LAHAT ng files sa repo `jx` (ipatong sa luma), Commit.
Settings > Pages > Deploy from a branch > main > Save.
Buksan ang https://USERNAME.github.io/jx/ sa Chrome at subukan muna ang camera.

## 2. Gumawa ng APK
Pumunta sa https://www.pwabuilder.com, i-paste ang link, piliin ang Package for stores > Android, i-download,
at i-install ang .apk na nasa loob ng zip. Itago ang signing key files; kailangan sa susunod na update.

## 3. Para mawala ang address bar sa APK
May kasamang assetlinks.json ang PWABuilder zip. Dapat itong makita sa
https://USERNAME.github.io/.well-known/assetlinks.json (sa ROOT, kaya kailangan ng repo na USERNAME.github.io,
sa folder na .well-known, at may walang-lamang file na .nojekyll).

## Paalala
- Kailangan ng internet sa unang bukas (hand-tracking model) at tuwing gagamit ng boses.
- Hindi nabubuksan ng JX ang ibang naka-install na apps.
- Kapag nag-update ng files, taasan ang jx-v4 sa sw.js.
