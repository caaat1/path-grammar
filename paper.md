# Is a, or belongs to? Folder paths that say which

## The blur

Open a folder called `user` in almost any project, and you may find something like this:

```text
user/
  admin/
  avatar/
  guest/
  settings/
```

Four folders, side by side, all looking alike. But they are not alike. An admin is a user, and so is a guest. An avatar is not a user. It belongs to one, and so do the settings.

The folder tree tells you that all four have something to do with `user`. It doesn't tell you what. You worked it out yourself, because you know what the words mean.

That stops working as soon as the words get less obvious:

- `order/return`: is a return a kind of order, or something that happens to an order?
- `message/template`: is it a message that serves as a template, or a template for writing messages?

Whoever made the folder knew the answer. The path didn't keep it. So the next person guesses, and places the next file by that guess. Someone else guesses differently. Nobody has done anything wrong, and still the structure slowly stops meaning anything.

The distinction itself is old. Librarians, who have been arranging things for much longer than programmers, [separate these relations](https://marciazeng.metadataetc.org/Z3919/43hierarchy.htm) in their standards: one thing can be a _kind_ of another, or a _part_ of it. Ordinary folders blur the two, because there is nowhere to write down which one you mean.

This article is about what happened when I gave it a place, and made every path say which relation it stands for. It took me several years to arrive here. What came out is small: two forms, one question to ask, and names that follow from the path.

It is a report, not a standard. I'll show you the grammar, some cases where it helped and one where it went wrong, and two ways to write it down. One of those uses parentheses in folder names. If you know them from Next.js or SvelteKit, set that meaning aside for now, because here they mean something else.

## The grammar

The grammar adds the missing piece with one mark: parentheses around the name of a folder that holds _kinds_ of something. Parentheses are one way to write it. Another comes [later](#notation).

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

## Notation

The grammar needs a way to mark a folder that holds kinds. It doesn't much care which. I suggest two marks, because these are the two I have really worked with:

- **parentheses:** `(user)/admin`
- **an equals sign:** `user=/admin`

Both say "an admin is a user". I also tried a plus sign for a short while, and other marks and positions come up below. I don't insist on any of them, and a better one may well exist. What I do insist on is that the path says which relation it means. How it says so is open.

A good mark should do four things:

- **read** as "these are kinds of X" without a legend;
- **sort** somewhere useful in a file list;
- **survive** shells, glob patterns, URLs and version control;
- **stay out of names.** If the mark can't appear in an identifier, a folder can never be confused with a name.

### Let sorting choose

The two marks sort differently, and you can use that. Here is the same folder written both ways:

```text
(animal)/        account/
(user)/          animal/
account/         animal=/
animal/          user/
user/            user=/
```

**Parentheses gather the kinds at the top.** They come before letters, so on every level the containers lead. That helps when you go down through several kinds in a row, as in `(element)/(builtIn)/(predefined)/(tagName)/(h)/1`. At each step, the next folder is already at the top.

**An equals sign keeps the kinds beside their base.** `user=` sits next to `user`, or very near it, so you see a thing and its kinds together. That helps when you move between the two, or when a folder holds many different things and only a few of them have kinds.

So the question is how you move through your files: mostly down through kinds, or mostly across between a thing and its kinds. Whichever you choose, use one mark in a project, not both.

Sorting by spelling isn't a new trick. In [a 2005 study of project folders](https://digital.lib.washington.edu/dspace/handle/1773/2031), some participants put "aa" in front of a folder's name to force it to the top of the list.

### Where the mark sits

Parentheses wrap the name and the equals sign follows it. A mark can also lead the name, or join two names into one:

| Position     | Example          | Where it sorts              |
| ------------ | ---------------- | --------------------------- |
| **Wrapping** | `(node)/element` | before all plain folders    |
| **Leading**  | `+node/element`  | before all plain folders    |
| **Trailing** | `node=/element`  | beside its base, or near it |
| **Joining**  | `node.element`   | right after its base        |

So it is mostly the position, not the sign, that decides how a mark sorts. A leading plus gathers the kinds at the top just as parentheses do.

Joining is the odd one out, and I have tried it too. It removes the container altogether. Kinds, and kinds of kinds, stand side by side:

```text
node/
node.element/
node.element.builtIn/
```

The whole ladder is visible in one list, in the right order, without opening a single folder. The price is that names grow with every level and repeat what stands above them, and renaming a base means renaming all its kinds. The dot has a problem of its own: to a programmer, `node.element` looks like a property, "the element of a node", which is the opposite of what it should say. Another joining sign might avoid that.

### What the two suggested marks cost

|                         | `(user)/admin`           | `user=/admin`     |
| ----------------------- | ------------------------ | ----------------- |
| Glob patterns           | some tools misread it    | fine              |
| Bash, unquoted          | syntax error             | fine              |
| PowerShell, unquoted    | runs `user` as a command | fine              |
| Windows `cmd`, unquoted | fine                     | splits the path   |
| Git Bash on Windows     | fine                     | rewrites the path |

A syntax error is a good failure: you see it, add quotes, and move on. The quiet failures cost more, and each mark has one.

Some JavaScript tools match files with a library that treats parentheses in a pattern as grouping. There, `src/(user)/**` doesn't match the folder `(user)`. It matches the plain `user` beside it, which in this grammar very often exists. Nothing fails. The tool just works on the wrong files. Writing the pattern as `src/[(]user[)]/**` fixed it in every matcher I tested.

Git Bash on Windows takes `user=/admin` for a variable holding a path, and helpfully rewrites it to `user=C:/Program Files/Git/admin`. In one of my projects a linter was run that way. It reported no problems, because it had found no files.

There is one more cost, and it is about people. Next.js and SvelteKit already give parentheses a meaning in their route folders: a group that is left out of the address. An equals sign is no way out, because there an ordinary folder name becomes part of the address. Inside route folders, follow the framework, and use the grammar everywhere else.

### If you want to look further

I tested other marks before settling on these. Perhaps you will see something in them that I missed.

- **A plus sign** passed every test, both trailing (`user+/admin`) and leading (`+user/admin`). The trailing one I tried in real code, the leading one only in tests. Its weakness is that it says nothing by itself: you have to be told that `+` means "kinds".
- **Plurals** (`users/admin`) read most naturally, until you meet _aircraft_, which is its own plural.
- **`#`, `%` and `&`** already mean something to URLs or shells, and break there.
- **`_` and `$`** are allowed in names, so they can't be told apart from one.
- **Quotes and backticks** are removed or executed by shells.

I prefer parentheses today, and I still haven't stopped looking. That is the strength of keeping the idea apart from its notation: I can change the mark without changing my mind about where anything goes.
