# Class Showcase Wall

A small web app where everyone in class posts the work they made this semester (stories, songs, images and data websites) and reacts to each other's posts.

**How it works:** every student has their *own copy* of the website and can redesign it however they like. All the copies read from and write to *one shared database*, so a post made on anyone's site shows up on everyone's.

```
 your site ─┐
 their site ─┼──►  shared class database (Supabase)
 my site ───┘
```

---

## Part 1: Get your own live copy (about 10 minutes)

1. **Sign in to GitHub.** Make an account at github.com first if you don't have one.
2. **Fork this repository.** Click **Fork** (top right) → **Create fork**. You now have your own copy.
3. **Turn on your website.** In *your* fork, go to **Settings → Pages**.
   Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, then click **Save**.
4. **Wait about a minute**, then refresh that Settings page. Your site's address appears at the top:
   `https://YOUR-USERNAME.github.io/REPO-NAME/`
   Open it, and bookmark it.
5. **Post something!** Add one piece of your work to the wall.

> If your instructor hasn't put the database keys into this starter repo, they'll give you two values. Paste them into `index.html` where it says `PASTE_…` (see Part 2 for how to edit).

---

## Part 2: Make it yours

### How to edit
1. In your fork on github.com, click **`index.html`**.
2. Click the **✏️ pencil** icon (top right of the file) to edit.
3. Make your change. To replace the whole file: click in the editor, select all (**Ctrl+A** / **⌘A**), then paste.
4. Click the green **Commit changes…** button. Type a short message describing your change (for example, *"make header purple"*), then click **Commit changes**.
5. About a minute later, refresh your live site to see the change.

Every commit is a **save point**. If you break something, you can always go back.

### Working with an AI assistant
1. Copy the **entire** `index.html` into the chat.
2. Ask for **one** change at a time, e.g.
   *"Here is my web app. Add a dropdown that filters posts by kind. Give me the complete updated file."*
3. Edit `index.html` (pencil icon), replace everything with the new version, then commit with a clear message.
4. Test it. If it's broken, tell the AI exactly what you see (an error message or a blank page). Or undo your change.

**Rules for the AI's code:**
- Don't change anything the **database depends on**. Look for comments marked `DATABASE`:
  - the two `SUPABASE_` lines
  - the `value="…"` of each option in *What is it?* (`story`, `song`, `image`, `data`, `other`). You *can* change the words people see, like `>Song / lyrics<`.
  - the names `posts`, `author`, `kind`, `title`, `body`, `link`, `likes` and `like_post`
  
  A good sentence to add to every request: *"Don't change anything marked DATABASE."*
- Anything a person typed must be displayed with `textContent`, **never** `innerHTML`.

### Feature menu (pick some!)
- 🎨 A complete theme makeover: colors, fonts, layout
- 🌙 A dark-mode toggle
- 🔎 Filter posts by kind (story / song / image / data)
- 📊 Sort by newest ↔ most liked
- 🎲 A "Surprise me" button that highlights a random post
- 🔢 A character counter under the text box
- 🏷️ Show how many posts of each kind there are

---

## Things to notice (we'll discuss these)

1. **The key in `index.html` is public.** Anyone can read it. Why is that OK? What actually stops someone from deleting your post?
2. **Try to delete or edit a post** (ask the AI how to do it with Supabase). What happens, and why?
3. **`textContent` vs `innerHTML`**: what could go wrong if posts were displayed with `innerHTML`?
4. **Your commit history.** Look at it under *Commits*. Could someone else understand what you did, just from your messages?
5. **What did the AI get wrong?** How did you notice?

**This wall is public.** Use first names only, and don't post anything you wouldn't put on a classroom wall.
