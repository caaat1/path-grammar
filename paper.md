# "Is a" or "belongs to"? Folder paths that say which

**In short.** A folder inside another one can mean two things: it _is a_ kind of the outer one, or it _belongs to_ it. Ordinary paths don't say which, so people guess. In this grammar, the path says it: `(user)/admin` means that an admin is a user, and `user/avatar` means that an avatar belongs to one. Names follow from the paths, as in `UserAdmin`. I find my way through my own files faster now, but nobody has measured it. If you keep only one thing from this article, keep the question: _is it one, or does it belong to one?_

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

I wrote this with an AI assistant. The grammar and the experience are mine. The assistant drafted the text, looked for related work, tested the marks and did the counting, and I steered it and approved every section. It also appears in one of the cases, and not at its best.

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

**General above, particular below.** What every user has, an admin has too. So `user/avatar` already covers an admin's avatar, and nothing more is needed until there is something special about it. Then that part goes in `(user)/admin/avatar`. And if avatars come in kinds of their own, those get a place as well:

```text
user/
  avatar/          any user's avatar
  (avatar)/
    generated/     an avatar made from initials
    uploaded/      an avatar the user has sent
(user)/
  admin/
    avatar/        what's special about an admin's
```

Avatars now stand in three places, and no two say the same thing. That an admin's avatar is a user's avatar goes without saying, because an admin is a user.

**Two kinds at once.** The same rule helps where a tree seems to force a choice. A piano is a stringed instrument, and it is also a percussion instrument. You don't have to choose. The piano itself still has one place, above both kinds, and each kind gets only the part that concerns it:

```text
(instrument)/
  piano/           the piano itself
  (percussion)/
    piano/         the part with the hammers
  (stringed)/
    piano/         the part with the strings
```

Every path is true, and the shortest one leads to the piano itself. Taking a piano apart needs care: whatever concerns both kinds stays above, and nothing is written twice. But that is the price of a good purchase. You pay it once, and from then on, in my experience, it's smooth sailing.

**Names follow paths.** Join the words of the path, drop the parentheses, and you have the name. A file called `type.ts` or `function.ts` adds no word to the name. It only says what sort of thing is inside. What a function does comes last in the path and first in its name.

| Path                            | Name            |
| ------------------------------- | --------------- |
| `user/type.ts`                  | `User`          |
| `(user)/admin/type.ts`          | `UserAdmin`     |
| `user/avatar/type.ts`           | `UserAvatar`    |
| `(user)/admin/find/function.ts` | `findUserAdmin` |

The order runs from general to specific, so it's `UserAdmin` rather than `AdminUser`, and related names sort together. It also works in reverse: seeing a name in the code, you can nearly always tell where its file is. The only thing the name doesn't tell you is the relation. `UserAdmin` and `UserAvatar` look alike, and only the path shows that one is a user and the other isn't.

You'd expect that to cause trouble. In several years of working my way here, and about a year of using the grammar in earnest, it hasn't once. I checked two of my projects, nearly 1,800 files together, and no two paths differ only by their marks. I think the language does most of the work: nobody takes an avatar for a user. And where the words are less clear, the import settles it:

```ts
import type { UserAdmin } from '../(user)/admin/type.ts'
import type { UserAvatar } from '../user/avatar/type.ts'
import type { MessageTemplate } from '../message/template/type.ts'
```

An admin is a user, and an avatar belongs to one. The last line answers a question from the beginning: this template is for writing messages. It isn't a message itself.

That is TypeScript, which I use most. The dots of a relative path can hide the mark, but only from files inside the same folder, and those show it in their own path. What does hide it is a package that hands everything out through one entry.

I also tried putting the relation into the names, with a sign, as in `User$Admin` or `User_Admin`, or with a word, as in `UserKindAdmin`. It would have closed even that gap. But whatever marks the relation is no longer free for real names. If there is also a type called `UserKind`, is `UserKindAdmin` an admin, or something that belongs to `UserKind`? The odds are low, but so were the odds of the problem it solved. And the names got longer and lost their elegance, so I let it go.

That's the whole grammar: two forms, one sentence to test them, and names that follow.

## What already exists

Very little here is new on its own. Three groups of people have worked on parts of it, mostly without meeting each other.

### Librarians

People who build thesauri had to solve this long ago. The American standard for them, [ANSI/NISO Z39.19](https://www.niso.org/publications/ansiniso-z3919-2005-r2010), says that a hierarchy can stand for three "logically different and mutually exclusive" relations. Two of them concern us here: a kind of something, and a part of something. (The third is a single named instance, as Cinderella is of fairy tales.)

It calls the first one "IsA", and gives a simple test: say "[narrower term] is a [broader term]". Then it adds a second look. All cacti are succulent plants, so cacti belong under succulents. But only some cacti are desert plants, so they don't belong under desert plants, even though the two often go together. That is the same rule as "a kind narrows" above, with better examples than mine. The piano is theirs too: the standard files it under both stringed and percussion instruments.

There are two differences. In the standard, marking which relation you mean is optional. In this grammar, you can't write a path without doing it. And the standard is stricter about parts. A carburetor isn't filed under cars, because other machines have carburetors too. My plain folder is more relaxed: it holds whatever belongs to a thing, whether that's a part, a setting or a helper.

The standard also says this about notation: "To eliminate problems in filing and searching, parentheses should be avoided in controlled vocabularies whenever possible." It warns that a search might take them for grouping. [Further down](#what-the-two-suggested-marks-cost), you'll see that exact problem in today's tools.

### People with too many files

Researchers have watched how people use folders for decades, and both relations turn up, side by side.

In [one study](https://digital.lib.washington.edu/dspace/handle/1773/2031), project folders were mostly a project broken into its parts. A folder for planning a wedding held one folder for each thing to decide. In [another](https://doi.org/10.1093/iwc/iww042), some people grouped files by what they were, such as music or photographs, while others made a folder for each element of a project. Many of those stayed empty for as long as the study ran. They were there to show what the project would need.

One participant described his project folders as being like a "taxonomy of things". A taxonomy is made of kinds. His folders, as I read the study, were made of parts. I don't think he was confused. He simply had no way to write the difference down, and neither does anyone else who uses ordinary folders.

### Programmers

Tying names to paths is common practice. Ruby's [Zeitwerk](https://github.com/fxn/zeitwerk) expects `my_gem/foo.rb` to define `MyGem::Foo`. PHP's [PSR-4](https://www.php-fig.org/psr/psr-4/) has a similar rule for classes. Both do it so that code can be found and loaded, and both get the benefit you saw above: from a name, you know where the file is. Neither says how a folder relates to the one above it.

Parentheses in folder names aren't new either. In [Next.js](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups) they mark a folder that "is for organizational purposes" and is left out of the address, and [SvelteKit](https://svelte.dev/docs/kit/advanced-routing) uses them in much the same way. It's the same sign with a different meaning, so it's worth saying out loud in any project where the two might meet.

### What is left

So librarians have the distinction, but not in folders. People have the folders, but no way to mark the distinction. Programmers have names that follow paths, but paths that don't say what they mean.

Putting the three together is what this article is about. I haven't found anyone who did it before. That may only mean I haven't looked in the right place, and if you know of someone, I'd be glad to hear.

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

## What it adds up to

The cases show single moments. Over time, the code as a whole changed too. I think it got better, and I think I know some of the reasons.

**One small question, asked everywhere.** The split has only two sides, and placing one folder decides very little. But the two projects I checked hold almost 1,200 folders inside other folders, and each is an answer to the same question. Most answers take a second. Now and then there isn't one, and it turns out that the code is mixing two things, as in the cases above. It's good to learn that early, while it's still cheap to fix.

**Doubt multiplies with depth.** Without marks, a folder inside another can be read in two ways. One level more makes four, then eight. A typical file in those projects sits four steps deep, which makes sixteen readings. The words rule out most of them. But suppose you judge each step right nine times out of ten: you'd still get the whole path right only two times out of three. With marks, every step says which of the two it is, however deep you go. A step can still be wrong, and then it misleads everything below it. But you can check each one by itself.

**Speed and quality feed each other.** When things are easy to find, I look instead of guessing, and I don't write again what already exists.

**It doesn't work alone.** Names that follow paths, one idea per folder and strict automatic checks of the code itself all lean on each other. I can't say how much each of them contributes.

## Notation

The grammar needs a way to mark a folder that holds kinds. It doesn't much care which. I suggest two marks, because these are the two I have really worked with:

- **parentheses:** `(user)/admin`
- **an equals sign:** `user=/admin`

Both say "an admin is a user". I also tried a plus sign for a short while, and other marks and positions come up below. I don't insist on any of them, and a better one may well exist. What I do insist on is that the path says which relation it means. How it says so is open.

A good mark should do four things:

- **read** as "these are kinds of X" with as little explanation as possible;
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

Sorting by spelling isn't a new trick. In the [study with the wedding folder](https://digital.lib.washington.edu/dspace/handle/1773/2031), from 2005, some participants put "aa" in front of a folder's name to force it to the top of the list.

### Where the mark sits

Parentheses wrap the name and the equals sign follows it. A mark can also lead the name, join two names into one, or be a folder of its own:

| Position     | Example          | Where it sorts              |
| ------------ | ---------------- | --------------------------- |
| **Wrapping** | `(node)/element` | before all plain folders    |
| **Leading**  | `+node/element`  | before all plain folders    |
| **Trailing** | `node=/element`  | beside its base, or near it |
| **Joining**  | `node.element`   | right after its base        |
| **Nesting**  | `node/_/element` | inside its base             |

So it is mostly the position, not the sign, that decides how a mark sorts. A leading plus gathers the kinds at the top just as parentheses do.

I have tried joining too. It removes the container altogether. Kinds, and kinds of kinds, stand side by side:

```text
node/
node.element/
node.element.builtIn/
```

The whole ladder is visible in one list, in the right order, without opening a single folder. The price is that names grow with every level and repeat what stands above them, and renaming a base means renaming all its kinds. The dot has a problem of its own: to a programmer, `node.element` looks like a property, "the element of a node", which is the opposite of what it should say. Another joining sign might avoid that.

I tried nesting as well. The mark is then a folder of its own, inside the base:

```text
user/
  _/
    admin/         an admin is a user
    guest/         a guest is a user
  avatar/          belongs to a user
```

The attraction is that everything about a user lives in one place. Move or delete the folder, and its kinds go with it, with no twin to forget or misspell.

But the extra folder needs a name, and `_` doesn't say what it holds. I considered it for the other side too: an underscore suggests something internal, so what belongs to a user could go in there, with the kinds outside. A mark that fits both sides doesn't tell you which one you're looking at. A word like `kind` would, but it could also be a real name. A pair of empty signs would too, `()` for the kinds and `{}` for what belongs. I tried those, but in a small font both look like a zero, and some shells trip over them.

With the kinds inside, the folder also appears in the path at every step down through them: `(user)/(admin)/regional` becomes `user/_/admin/_/regional`. In the two projects I checked, an average file would sit three folders deeper. I delete a module now and then, but I read paths all day, and `(user)/admin` reads better to me.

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

- **A plus sign** passed every test, both trailing (`user+/admin`) and leading (`+user/admin`). The trailing one I tried in real code, the leading one only in tests. Every mark has to be explained once, but a plus gives you nothing to remember it by. Parentheses at least look like a container, and an equals sign half says "is".
- **Plurals** (`users/admin`) read most naturally, until you meet _aircraft_, which is its own plural.
- **`#`, `%` and `&`** already mean something to URLs or shells, and break there.
- **`_` and `$`** are allowed in names, so they can't be told apart from one.
- **Quotes and backticks** are removed or executed by shells.

I prefer parentheses today, and I still haven't stopped looking. That is the strength of keeping the idea apart from its notation: I can change the mark without changing my mind about where anything goes.

## Limits

I like this grammar, so I'm not its best judge. Here is what speaks against it, as far as I know.

**Nobody has measured it.** I move through my own files faster than I used to. But I also built the structure, and I know where everything is. A fair test would take people who know neither project, give them ten files to find in one built this way and ten in an ordinary one, and time them. I haven't done that. Until someone does, take the speed as one person's impression. The same goes for quality. I changed several habits at once, and I have no copy of my projects written without them.

**"Belongs to" says little.** A part, a setting, a helper and a function that works on the thing all end up in the plain folder. The plain form really promises only one thing: what's inside is _not_ a kind. I have tried to make paths say more. In `user/login()/credentials`, you can see at once that `login` is a function. I also tested square brackets for arrays and braces for objects. Sometimes it was a little clearer. But every sign is one more thing to learn, one more thing to change when the code changes, and one more thing for tools to trip over. I came back to the two simple forms, because they give the most for the least. Two relations can be learned in a minute, and I doubt that five could.

**Nothing checks it.** A compiler will tell you that an import is broken. It won't tell you that "not found" is no route. Every path is a claim, and a wrong claim looks as tidy as a right one. The only check is somebody saying the sentence aloud.

**One thing can need two folders.** `user` and `(user)` have to be spelled alike, and nothing ties them together. Keeping the kinds [inside the base](#where-the-mark-sits) would, but at a price. I use a VS Code extension, [Folder Templates](https://marketplace.visualstudio.com/items?itemName=huuums.vscode-fast-folder-structure), set up to create both from a single word. When I've made the pair by hand, I have sometimes mistyped one of them. It never got far. My spell checker doesn't look at folder names, but it does look at code, and the typo had travelled into the names and the imports. That is a quiet benefit of names that follow paths: each word is written more than once. Only a typo that makes another real word would slip through.

**It has to be learned.** The rules are few, but they have to be known. I've shown how a mark can be read backwards by someone who had the rules in writing. To a newcomer who hasn't seen them, the parentheses are just noise.

**It takes time.** A question that is always there keeps asking. In a recent stretch of work on one project, about one commit in four moved a file. I think it pays off, but it isn't free.

**Paths and names get long.** One idea per folder means many folders, and names that follow paths grow with them. An editor takes away most of the typing, but not the reading.

### When not to bother

- **The project is small,** or won't live long. If you can see all the files at once, you don't need a grammar for them.
- **A framework decides** where files go. Follow the framework.
- **The team doesn't want it.** A grammar only one person speaks is worse than none, because everyone else will read meaning into marks that were placed by accident.

## The question that stays

You can take any part of this and leave the rest. Use other marks, or no marks at all. Keep your names as they are.

But the next time you create a folder inside another one, ask which it is: _is it one, or does it belong to one?_ If you can answer at once, the path is probably right. If you can't, the trouble isn't the folder. You have just found something about your project that nobody has decided yet.
