# Outline

Written for working developers, as a long article, in the form of an experience report.

**The claim.** Library science separates "is a kind of" from "is part of". Ordinary folders blur them. This is what happened when I made every path say which one it means.

1. **The blur.** Open a folder called `user` and find `admin`, `avatar` and `settings`. An admin is a user; the other two belong to one. Nothing in the path tells you, so everyone guesses, and each new file is placed by taste. _Drafted in [paper.md](paper.md)._
2. **The grammar.** Two forms, one test, one exception for a thing of two kinds, and names that follow from paths. _Drafted in [paper.md](paper.md)._
3. **What already exists.** Librarians separate the two relations, but not in folders; people use both in folders, unmarked; programmers tie names to paths. See [source.md](source.md). _Drafted in [paper.md](paper.md)._
4. **Cases from real projects.** _Drafted in [paper.md](paper.md)._
   - "Not found" is no route, so its handler doesn't sit among the routes.
   - A handler map is no route either, and asking where it belonged helped separate a general service from the app.
   - A path that was read backwards, and what made it easy to misread.
5. **What it adds up to.** One small question asked at every folder, doubt that multiplies with depth, and what that does for the quality of the code, as far as one author can tell. _Drafted in [paper.md](paper.md)._
6. **Notation.** Two suggested marks, parentheses and `=`, chosen by how they sort, with what each one costs; where a mark can sit; other candidates. The idea doesn't depend on any of them. _Drafted in [paper.md](paper.md)._
7. **Beyond code.** A language methodist adopts it for work files: what was kept, what was dropped, and what that says about the essential part.
8. **Limits.** One author, no measurements yet, the time it takes, and a "belongs to" that covers several different relations. When not to bother: small projects, or teams that won't share the habit. _Drafted in [paper.md](paper.md)._

**Closing thought.** The notation is optional. The question "is it one, or does it belong to one?" is not. _Drafted in [paper.md](paper.md)._

## Open

- Once the projects behind section 4 are finished, link to them as live examples.
- Does "Say it once" in section 2, with its exception, state the rule correctly?
- Should the `user` example give way to a real one, such as `url/pathname` beside `url/(pathname)/rooted`?
- Section 7 needs the methodist's consent, and notes taken while the adoption is fresh.
- Section 8 would gain from a small measurement, such as the time to find ten files in a structured project and in an ordinary one.
- An appendix for the finer rules: words that stay whole, the rival-name test, index files.
