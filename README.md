# Application Writing Skill for Claude
## Why did i make this?
I was tired out during my job search constantly tailoring my resume and cover letter to each position, using way too much time writing manually and prompting Claude, where i would often forget what prompt worked.
Therefore i made this skill for myself which triggers whenever i give Claude a job description where it helps me write drafts for both my resume and cover letter.
## How does it work?
This is my first Claude skill and is still getting tweaked. The skill works in the following way:
- Claude reads the `references/profile.md` which contains a list of all my experience, tools ive used, projects, etc.
- Decides if mode 1 or 2 is getting runned:
  - Mode 1: Writes a section of a resume or a full resume directly in the chat, seperated into sections. Checks to see if non-technical experience can also be applied to the job listing.
  - Mode 2: Writes a cover letter based on the rules given and uses IDAs cover letter structure.
- Follows a writing guide on what tone to use, what style to avoid and certain words.
- A example output is given to guide Claude in what format i wish for it to produce.
## How to use it yourself
Using a skill in Claude is easy. Download this repo locally, zip the folder and go into your Claude account.

**BUT BEFORE:**
To use this skill yourself, first you must create a easy to read `profile.md` and put it in the references folder, with the **excact** file name. You would probably also need to tweak the SKILL.md file a bit as some experience mentioned is personal to myself and may not apply to you.
