# מועדון "יותר לחינוך!" — the form's public address

`form/index.html` shows the live Teacher Club Apps Script web app (repo `omri-il/Teacher-Club-TLV`) in a
full-screen `<iframe credentialless>`. Apps Script shows "Sorry, unable to open the file at this time" to a
browser signed in to several Google accounts; a credentialless frame loads with no cookies, so it opens.
A plain iframe does NOT fix Chrome. Only the query string (`p`, `t`, `fill`, `admin`) is passed on; the
`/exec` base is fixed in the file (a new deployment id → change `EXEC`). The root page forwards to `form/`.

`admin/index.html` is the admin page's own address (`/admin/`): the same frame, always on `EXEC?admin`.
It passes nothing from the query. A new deployment id → change `EXEC` in BOTH files.
