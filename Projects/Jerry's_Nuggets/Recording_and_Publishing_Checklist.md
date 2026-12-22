# Recording and Publishing Checklist

The steps from "which post?" to "it's out there," with who does each one. Recording and publishing are separate jobs: on a recording day, "done" means recorded and handed off, nothing more. Publishing runs on its own steady rhythm from the pile of finished recordings.

Each post carries its own copy of the checklist as checkbox properties in its YAML (see the bottom of this page), so its progress shows in Obsidian and in [[Active Queue.base]] without ever appearing in the published post.

Owners: **Jerry**, **Jenn**, **Claude**. Steps marked (Jenn) are hers by default, so the work moves forward without Jerry having to decide to hand it off.

## 1. Pick (Jerry, 2 minutes)

- [ ] Take the next post from a series list: [[Snip! Series]], or Maps as meeting places in [[Threads]]. Pick before the recording day, not during it.

## 2. Prep (Jerry, 10 minutes)

- [ ] Move any written draft under a `## Written draft` heading at the bottom of the note, so nothing is lost.
- [ ] Boil it down to four or five talking points, plus one or two exact lines worth keeping word for word. Only these go on the teleprompter.

## 3. Set up (Jerry, once, then reuse)

- [ ] Device:
- [ ] Settings:
- [ ] Lighting:
- [ ] Export format:

(Fill these in once with the setup that works, then stop thinking about it.)

## 4. Record (Jerry)

- [ ] Talk from the points, not a script. One good take is enough.
- [ ] Tick `recorded` in the note's properties.

## 5. Hand off (Jerry, 1 minute)

- [ ] Drop the raw file in the shared folder for Jenn: (folder name to agree with Jenn). This is the only handoff. Tick `handed_off`.

## 6. Edit the video (Jenn)

- [ ] Trim the start and end; note how many seconds came off the front (Claude needs it for chapters).
- [ ] Add the opening overlay and the end screen (templates on the PJB design canvas).
- [ ] Captions, thumbnail export.
- [ ] Upload to YouTube as unlisted, for Jerry's one review pass. Tick `edited`.

## 7. Text (Claude)

- [ ] Transcript cleaned up. For recorded calls, use the Call Cleanup skill. For solo posts, merge the transcript with the written draft: the transcript is the spine, and the draft supplies the precise wording where it says things better.
- [ ] Chapters for YouTube, three title options plus a YouTube title, five hashtags, links into Jerry's Brain.
- [ ] Tick `text_ready`.

## 8. Review (Jerry, one pass)

- [ ] Watch the unlisted video and read the text once. Approve, or mark changes in one go.

## 9. Publish (Jenn or Jerry)

- [ ] YouTube: make public; description with chapters, links, the PickJerrysBrain.com link and a link to the text version.
- [ ] Substack: post with the video embedded, title plus subhed, and a separate email subject line that carries the hook.
- [ ] Cross-post to Medium and LinkedIn; fill in the footer links in the note.
- [ ] Tick `published`.

## 10. Be findable (5 minutes)

- [ ] The title says plainly what the post is about; the first two lines of every description say who it's for and what they'll get.
- [ ] The text version is public, not only the video.
- [ ] The same one-line bio and PickJerrysBrain.com link everywhere.
- [ ] Tick `findable`.

## 11. Close the loop (Jerry)

- [ ] Link the post into the right Thought in Jerry's Brain.
- [ ] Update the note's `status` and `date posted`, and its status on [[Threads]] and its series page.
- [ ] A LinkedIn post with the hook in the text, tagging a few people it's genuinely relevant to.
- [ ] Tick `brain_linked`.

## For recorded calls and interviews

Same checklist, with these changes.

Before the call (Jerry):

- [ ] The guest has agreed to a public recording, and knows they'll see it before it's posted and can ask for edits (the consent and release form).
- [ ] Create the call's hub Thought in Jerry's Brain, named "YYYY-MM-DD Title," and link in what's likely to come up.
- [ ] Zoom cloud recording on, with its transcript.

After the call, in place of steps 2–5 and 7:

- [ ] Jerry keeps curating into the hub Thought while the call is fresh.
- [ ] Download Zoom's transcript file (.vtt) and the video; drop both in the shared folder.
- [ ] Jenn trims the video and notes the seconds cut from the front.
- [ ] Claude runs the Call Cleanup skill: chapters, linked items, cleaned transcript, title options and hashtags. Jerry supplies any bra.in short links it asks for and resolves the names it flags.
- [ ] The guest sees the video and text before they go public.

Steps 6, 8, 9, 10 and 11 stay the same.

## The backlog of finished videos

Videos already recorded but never posted are a ready-made buffer. List them here, then run one a week through the checklist, starting at step 5.

- (to inventory)

## Properties to add to each post

The YAML block is the part between the two `---` lines at the very top of a note. Obsidian shows it as the Properties panel at the top of the note, and it never appears in the published post. Any property set to `true` or `false` shows in that panel as a checkbox you can click.

So to give a post its own checklist, add these lines inside its YAML block, just above the closing `---` (or add them to the new-page macro so every new note starts with them). Tick each box as that step is done.

```yaml
recorded: false
handed_off: false
edited: false
text_ready: false
published: false
findable: false
brain_linked: false
```
