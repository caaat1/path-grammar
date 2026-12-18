# Is a, or belongs to? Folder paths that say which

## The grammar

A folder path already says that two things are related. It doesn't say how. The grammar adds that missing piece with one mark: parentheses around the name of a folder that holds _kinds_ of something.

```text
user/
  type.ts          User: the user itself
  avatar/          belongs to a user
  settings/        belong to a user
(user)/
  admin/           an admin is a user
  guest/           a guest is a user
```

`(user)/admin` reads "an admin is a user". `user/avatar` reads "the avatar of a user". The plain folder holds the thing itself and whatever belongs to it. The parenthesized one holds only its kinds.

**The test.** To place something, say the sentence "every \_\_\_ is a user". Every admin is a user, so admins go in `(user)`. Not every avatar is a user (none are), so avatars go in `user`. Compound words can mislead here. "User settings are settings" is true but answers the wrong question. The folder is called `user`, so ask whether settings are a user.

**A kind narrows.** Every member of a kind must be a full member of the base. Take a half-filled registration form that may still lack an email address. It resembles a user, but the rest of the code can't treat it as one, so it fails the test. It belongs in `user/draft`, not `(user)/draft`.

**Paths chain.** Kinds can have kinds, and the marks line up: `(user)/(admin)/regional` says a regional admin is an admin, and so a user. One plain step changes the reading. In `(user)/admin/permission`, the permission belongs to an admin. It isn't a user, however many parentheses stand before it.

**Say it once.** An admin's avatar is also an image, but `(user)/admin/avatar` doesn't have to say so. Each thing states what it is in one place, on the branch where it lives whole. Anything below that is simply placed with its owner.

**Names follow paths.** Join the words of the path, drop the parentheses, and you have the name. What a function does comes last in the path and first in its name.

| Path                            | Name            |
| ------------------------------- | --------------- |
| `user/type.ts`                  | `User`          |
| `(user)/admin/type.ts`          | `UserAdmin`     |
| `user/avatar/type.ts`           | `UserAvatar`    |
| `(user)/admin/find/function.ts` | `findUserAdmin` |

The order runs from general to specific, so it's `UserAdmin` rather than `AdminUser`, and related names sort together. It also works in reverse: seeing a name in the code, you can nearly always tell where its file is. The only thing the name doesn't tell you is the relation. `UserAdmin` and `UserAvatar` look alike, and only the path shows that one is a user and the other isn't.

That's the whole grammar: two forms, one sentence to test them, and names that follow.

## Cases

Rules look convincing next to examples invented for them. These three cases come from my own projects. Each one began as a small question about where a file should go.

### "Not found" is no route

A web app keeps a map from each address to the function that shows its page. What should happen when no address matches? The usual answer is a catch-all: an entry called `*`, sitting among the routes like any other.

While tidying up, I gave it a folder of its own beside the real ones:

```text
(route)/
  home/
  notFound/
  user/
```

It looked neat. Read aloud, it says "not found is a route", and it isn't: it's what happens when there is no route. The folder lasted five minutes.

Taking it out improved more than the folder. The list of routes now held only routes. The catch-all had also been hiding a small flaw: a visitor who typed the address `/*` was treated as having found a route. It never showed, because that route led to the "not found" page anyway. But the code believed something untrue, and the path had been saying so.

### A handler map is no route either

In the same app, two kinds of routing code had grown together. One was general machinery that could serve any app. The other was this app's own pages. I wanted them apart, and most files were easy to sort. The difficult one was the map itself, which ties this app's addresses to this app's pages.

The obvious place was next to those pages, as `(route)/handler/map`. But that path starts by claiming that whatever comes next is a route, and a handler is not one. The plain folder, `route/handler/map`, read correctly, but it belonged to the general machinery I was trying to separate.

With both places ruled out, the real question appeared: what does this map belong to? It belongs to the app. There was already an `app` folder, holding little more than the app's name. The map went there, and the pages followed:

```text
route/
  handler/map/       any map from routes to handlers
app/
  name/              this app's name
  route/handler/map/ this app's map
  (route)/
    home/            the home page is a route of this app
    user/
```

Today the general half imports nothing from `app`. I had felt that the two were mixed before any folder told me so. What the grammar did was refuse the convenient answer until I found the right one.

### A path read backwards

The third case is a failure. I work with an AI assistant, and I had explained the grammar to it in writing. It still read a path the wrong way round and argued from that reading, fluently and at length. I gave in, changed the structure, and later changed it back.

The original path needs too much background, so here is the same mistake in familiar words. Take `user/(role)/editor`. It says that an editor is a role. The assistant took it to say that a role is a kind of user, and objected, reasonably enough, that a role is no such thing.

I can see how it happens. The parentheses stand around `role`, so they seem to say something about `role`. In fact they speak about whatever is inside that folder. A mark that sits on one word and describes the next one is easy to misread, and people can do it as easily as machines.

Two habits have helped since. Before arguing from the grammar, quote its written definition. And say the whole sentence, "an editor is a role", rather than trusting a glance.

### What the cases share

None of these questions was about folders. One was about what counts as a route, one about what the app owns, and one about what a mark refers to. The folders only made the questions hard to avoid.
