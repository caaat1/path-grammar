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
