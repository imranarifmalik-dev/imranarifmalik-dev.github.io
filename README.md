# J-ATLAS universal links (2026-12-15)

The whole of the GitHub Pages site `imranarifmalik-dev.github.io` (a public repository of that name holding only these
files). iOS reads `.well-known/apple-app-site-association` and then opens `https://imranarifmalik-dev.github.io/j/new`
(also `/j/record`, `/j/meeting`) straight in J-ATLAS, with no "Open in J-ATLAS?" question. The pages under `j/` only
show when J-ATLAS isn't installed. Nothing personal: the team id and bundle id are in every copy of the app anyway.
`.nojekyll` makes GitHub Pages serve the `.well-known` folder.
