# nomeku-media

Public video files for Nomeku's scheduled posts (YouTube Shorts and Instagram Reels, posted through Buffer).
Buffer needs a public link to each video, so the finished videos live here.

- Only finished, already-public (or scheduled-to-be-public) videos go in this repo. No sources, recordings, drafts or private files.
- `videos/archive/` (branch `main`): the videos posted before Dec 8, 2026 (videos 01-06, batch 2, long videos 01-02), kept for reposts and new platforms.
- `queue/ready.json` (branch `main`): the posts planned for Buffer (slot, video link, captions, test arm). The scheduled task
  "Nomeku daily queue refill" reads it every morning and schedules what is due in the next 3 days.
- Links used by Buffer: `https://cdn.jsdelivr.net/gh/note-ku/nomeku-media@<commit>/videos/YYYY-MM/<video-name>.mp4`, pinned to the commit that added the file.

## Why the posted videos live on the `posts` branch

jsDelivr serves a commit only while the repo at that commit is under 50 MB (single files under 20 MB). `main` is bigger than that
(the archive), so links into `main` do not work on jsDelivr. The videos for Buffer therefore go on the branch `posts`, one commit per
posting day (6 files, about 20 MB), and each commit removes the previous day's files from the tree. A Buffer link pins its own
commit, so earlier links keep working. To see every video ever posted, browse the history of `posts`, not its latest tree.
The first posts (Dec 8-9) are in commit 05e4b05, which both branches share.

Nomeku · https://nomeku.com
