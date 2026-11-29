# Upstream sync

`UPSTREAM_COMMIT` is the commit of storytold/photocraft that ADD Photo was last taken from. The
weekly sync reads it, renames the newer upstream changes the same way (PhotoCraft -> ADD Photo,
`photocraft` -> `add-photo`, `ai.storyteller.photocraft` -> `com.addindividualsolutions.add-photo`,
storytold/photocraft -> DanielPierre2023/add-photo) and merges them, then moves it forward.
