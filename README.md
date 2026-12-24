# Aziron Harness: media files

The video files for **https://harness.aziro.com**. The website itself is in [aziron-ai/harness](https://github.com/aziron-ai/harness).

They are kept apart on purpose: a change to the website then never copies the videos, and this repository changes only when a video changes.

| File | Video |
|---|---|
| `ep01.mp4` | 1. Sign in and look around |
| `ep02.mp4` | 2. Add a model provider |
| `ep03.mp4` | 3. Create a plan |
| `ep04.mp4` | 4. Create a virtual key |
| `ep05.mp4` | 5. Connect Claude Code |
| `ep06.mp4` | 6. Connect Claude Desktop |
| `ep07.mp4` | 7. Connect Claude in Excel |
| `ep08.mp4` | 8. Smart routing |
| `ep09.mp4` | 9. Requests, tokens and cost |
| `ep10.mp4` | 10. MCP tools |
| `ep11.mp4` | 11. People and approvals |
| `ep12.mp4` | 12. Limits, safety and the audit trail |

## Replace or add a video

1. Put the new file here under the same name (H.264 video, AAC sound, `.mp4`, at most 100 MB).
2. Commit and push to `main`. GitHub Pages publishes it a minute or two later.
3. If the spoken text changed, also replace the poster and the `.vtt` file in the website repository. A new video needs an entry in `content/site.json` there.

Keep each file under 100 MB and the whole repository under 1 GB. These are limits of GitHub Pages.
