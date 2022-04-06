# [TICS](https://fathom7.com) Style Guide

<a name="purpose"></a>
## Purpose

The following article details **Truly Integrated Computing's** *default style guide* that should be followed **AT ALL TIMES**. This article covers a variety of topics: commit strategy, GitHub and Jira best practices, naming conventions, directory structure, and best practices for different aspects of Program Development at TICS.


<a name="specificity note"></a>
##### Note: 
Many of the following principles are written as **un-specific** guidelines as the overarching principles and concepts can be applied to any language. However, on occasion a "LANGUAGE SPECIFIC" tag is added to denote a guideline that applies to only one or a few languages. _If you do not know counterpart to a specific section, please ask and a special note will be added for future reference._

<a name="style disclaimer"></a>
##### ***Disclaimer:***
*Style guides are entirely Studio dependent, so while you may be familiar with a particular concept ensure you are familiar with how WE do things here as a team.* As always, our practices and methods are subject to change, and hardly ever set in stone: 
> ###### "There is a better way to do it... Find it!" 
> *Edison*

<a name="contact"></a>
##### ***In Case of Inaccuracies:***
*Please contact @[JohnMurwin](jmurwin@fathom7.com) with changes to be made.*

---
<a name="toc"></a>
## Table of Contents

> [Document Purpose](#purpose) 
>
> [Table of Contents](#toc)
> 
> 0. [Important Terminology](#0)
> 1. [Principles of the Style Guide](#1)
> 2. [How to Be a Good Committer](#2)


---
<a name="0"></a>
## 0. Important Terminology

Before we get into some specific guides and examples, a few important terms are highlighted below to help with any misunderstandings. 

***Will be filled out over time...***

---
<a name="1"></a>
## 1. Principles of this Style Guide

These principles have been adapted from [idomatic.js style guide](https://github.com/rwaldron/idiomatic.js/).

<a name="1.1"></a>
### 1.1 If your project already has a style guide, you should follow it

In general, if you are working on a project or with a team that has a pre-existing style guide, it should be respected. *Any inconsistency between an existing style guide and this guide should defer to the existing style guide.*

Style guides should be living documents however and you should propose style guide changes this guide if you feel the changes benefit all usages.

> ###### "Arguments over style are pointless. There should be a style guide, and you should follow it."
> [_Rebecca Murphey_](https://rmurphey.com)

<a name="1.2"></a>
### 1.2 All structure, assets, and code in any TICS Project (_specifically inside of a editor)_ should look like a single person created it, no matter how many people contributed

Moving from one project to another should not cause a re-learning of style and structure. 

Conforming to a style guide removes unneeded guesswork and ambiguities and it allows for more productive creation and maintenance as one does not need to think about style: simply follow the instructions. 

This style guide is written with best practices in mind, meaning that by following this style guide you will also minimize hard to track issues.

*Keep in mind some languages have very specific styling, practice good language style where applicable.*

<a name="1.3"></a>
### 1.3 Friends do not let friends have bad style (Period)

If you see someone working either against a style guide or with no style guide, try to correct them.

When working within a team or discussing within a community such as [Unreal Slackers](http://join.unrealslackers.org/), it is far easier to help and to ask for help when people are consistent. Nobody likes to help untangle someone's Blueprint spaghetti or deal with assets with names they can't understand.

If you are helping someone who's work conforms to a different but consistent and sane style guide, you should be able to adapt to it. If they do not conform to any style guide, please direct them here.

<a name="1.4"></a>
### 1.4 A team without a style guide is no team of mine

When joining our team one of your first questions should be "Do you have a style guide?". And the second should be "What is your style guide?". Read on for full details.

<a name="0.5"></a>
### 1.5 Don't Break The Law

TICS employees aren't lawyers, but don't introduce illegal actions and behavior to a project, including but not limited to:

<ul>
    <li> Distributing content you don't have the rights to distribute </li>
    <li> Infringing on someone else's copyrighted or trademarked material </li>
    <li> Stealing content </li>
    <li> Not following licensing restrictions on content, e.g. not attributing when attributions are needed </li>
</ul>

--- 

**[⬆ Back to Top](#toc)**

---

<a name="2"></a>
## 2. How to Be a Good Committer

Commits are at the heart of what we do when working in and out of repositories for our code. Thus, it is incredibly important to understand the what, how, and why of being a 'Good Committer'. Below is a step by step break-down to help '1-up your commit game'.

#### Sections

> 2.1 [Many More Much Smaller](#2.1)

> 2.1.1 [Small Commits](#2.1.1)

> 2.1.2 [Benefits of Small Commits](#2.1.2)

> 2.1.3 [When to Commit](#2.1.3)

> 2.1.4 [Final Thoughts](#2.1.3)

> 2.1.e [Small Commit Examples](#2.1-examples)

> 2.2 [Committing, Conventionally](#2.2)

> 2.2.1 [Small == Concise, Small != Short](#2.2.1)

> 2.2.2 [The Version to Commit Interaction](#2.2.2)

> 2.2.3 [The Conventional Commit Framework](#2.2.3)

> 2.2.3.1 [Conventional Commit Structure](#2.2.3.1)

> 2.2.3.2 [The 'Big Three' Types](#2.2.3.2)

> 2.2.e [Conventional Commit Examples](#2.2-examples)

> 2.2.4 [Table of valid `<type>` flags](#2.2.4)

> 2.2.5 [Additional commit style rules](#2.2.5)

> 2.2.6 [Resources](#2.2.6)

> 2.3 [Conclusion](#2.3)


<a name="many-more-much-smaller"></a>
<a name="2.1"></a>
### 2.1 Many More, Much Smaller

As a company we practice a philosophy coined: *“Many More, Much Smaller”* from the Geepaw of programming (literally, his name is Geepaw Hill). Normally, we reserve this idea for how to break down the massive feature sets in software so you will see us practice this in depth when we are creating tasks and user stories, but it is still applicable in theory here. Essentially the idea is that to deliver more value faster, you should instead work on delivering Many More Much Smaller items continuously (you can read/watch his series [here](https://www.geepawhill.org/2021/09/29/many-more-much-smaller-steps-first-sketch/)).

So how does that relate to commits?
For us, we do it exactly as he says: *write many more, much smaller* commits. When you are working on a task, as you complete a small portion of the item assigned to you, you stage and commit the items related to that work that you just did. And then you move onto the next piece; stage and commit those, and so on and so forth until the task is complete.



<a name="small-commits"></a>
<a name="2.1.1"></a>
#### 2.1.1 Small Commits
In general, this practice of ‘Small’ Commits is considered to be best practice when working with a team. Essentially your goal on ‘when should I make a commit’ should be this: the smallest unit of work that represents a *cohesive*, *testable*, **buildable** feature. 
> Remember: a 'feature' can be smaller than the larger ‘feature branch’ you are working on. Consider a new button to login: the button object, the color of the button, the click animation, and the API call are all 'features' of that button 'feature'. Cool? *Cool*

**Note**: When we talk about 'small' commits we are refereing the the *quantity* of objects in a commit, we will talk about 'small' messages later in [2.2 Conventional Commits](#2.2).


<a name="small-commits-benefits"></a>
<a name="2.1.2"></a>
#### 2.1.2 Benefits of Small Commits
There are 5 main benefits to writing commits like this:

<ol>
  <li>Small, frequent commits prevent you from losing work when the universe eventually implodes*. Or more likely:</li>
  <li>If you mess something up (either now or after a feature has been merged) you can ‘rollback’ one change (commit) and not the entire thing. Meaning less work lost, less time validating functionality, and less down time for the client.</li>
  <li>Feedback. Your fellow devs can get changes sooner than if you wanted to the end to commit everything as one large commit. Want help with a new feature or a bug? You’re gunna want to push your code so they can check it out on their local machine anyway so do it before you have to. This also allows you to get feedback from tools like our CI system, tests, and other automated items that can help make your code better come review time. Remember, the faster we get feedback, the faster we complete the correct feature.</li>
  <li>When you do small check-ins here and there, you’re much less likely to conflict with other’s work. This mostly applies to features as a whole, but the practice extends to commits as well.</li>
  <li>But most importantly, it’s just easier to read. A good small commit history allows someone to easily look through your branch history and see exactly what you did and the order you did them in. Small commits allow us to easily partition and see exactly what was changed and what wasn’t. See below, which one is easier to understand what actually happened at a glance?</li>
</ol>

> **Editors Note:** Insert choice of terrible no good very bad event here. Also, I do believe in the case of the universe imploding, how you choose to commit would have 0% chance of actually mattering… physics and whatnot.


<a name="when-to-commit"></a>
<a name="2.1.3"></a>
#### 2.1.3 When to commit
<ul>
    <li>Never deliberately make a commit that will leave the repo in a broken state, even if you intend to shortly make another commit that will fix it. Commits like this can easily get forgotten, lost, or misunderstood and introduce a variety of issues that need to be retroactively solved.</li>
    <li>Prefer single commits for single logical ‘units of work’ and avoid commits that introduce “partial” changes or features that are not functional without further commits. Like above these kinds of commits have a large likelihood of causing problems if not caught correctly. If you have work in progress but want to make a commit, learn how to use the Stash feature.
        <ul>
            <li> See [here](https://www.atlassian.com/git/tutorials/saving-changes/git-stash) for more on what and how to stash.</li>
            <li> To be a little more explicit: If you change the name of a variable in 12 locations, don’t make 12 separate commits. That is 1 logical ‘unit of work’ and so it should be 1 commit together, not separate.</li>
        </ul>
    </li>
    <li>Avoid ‘compound commits’ of several unrelated changes included together. The items inside a singular commit should all relate to each other to deliver the feature or item added. Practicing this ensures that once Code Review time comes, we can assume that every file changed is important so that we can focus on context and content rather than validity.</li>
  <li>Changes to documentation, styling, testing, or external systems and dependencies (CI, npm, docker, etc.) should be in their own commits even if they relate to the feature being added. This helps us later extract only the code changes and not miscellaneous files and add-ons that don’t contribute directly to buildable code.</li>
  <li> Because our commits are much smaller, they are more focused. So it’s much easier to be more concise and easily state the purpose of that small commit. If you only did one thing, that’s exactly what you did: so, write it.</li>
  <li> Lastly is a software colloquialism: “nobody wants to write documentation, but everyone will have to read it”. Taking a few extra seconds to organize your commits in a logical, and methodical way ensures good maintenance for the project and provides a good paper trail for everyone to follow.</li>
</ul>

<a name="A final thought"></a>
<a name="2.1.4"></a>
#### 2.1.4 A final thought

The interaction between *Many More Much Smaller* commits and our idea of short-lived small feature branches is slightly paradoxical. When you write a lot of small commits all the time, it is very easy to end up with very large pull requests come review time, making the review much harder even if you did smaller commits and each one is easy to understand. Which is definitely, *not* small.

This paradox reinforces our use of small *short lived* feature branches. Breaking features down into small components ensures that branches can’t live very long, because you physically can’t make enough commits to keep it alive. By the time you write a handful of commits, that feature should be pretty much complete and ready to sign off. And thus we link: many more commits, much smaller features. 

**By committing more much smaller, we actually do a lot less..**
*Don’t think about it too hard*, you’ll understand when you’re older.


<a name="2.1-examples"></a>
#### 2.1 Examples

##### 2.1e1 Worst Case Scenario
```sh
git commit -m "Did some changes"
# pushed 23 changed files to branch
```
> Horrific and very bad, ***please no***. Not only is it hard for someone to understand what `some changes` mean, its followed up by a very large amount of files committed all at once. To fix a mistake, rollback changes, or integrate conflicting files we have to worry about all 23 files, not just a few. *If you learn nothing else, please learn to not do this.*

##### 2.1e2 Slightly Better, But Still Confusing
```sh
git commit -m "[issue-id] Fixed CSS Vulnerability in main page + new accessibility in dropdowns + add tests for new components + new dependencies"
# pushed 20 changed files to branch
```
> Equally as bad, but at least you tried… The commit message is hard to read at a glance with far too many items (while explicit), and still has way too many files committed together.

##### 2.1e3 Perfect! Amazing! Beautiful! Etc.
```sh
git commit -m "[issue-id] Fixed CSS vulnerability in main page/tooltip"
# pushed 2 changed files to branch
```
> See how much better that last issue is to read and verify? When reading that in a larger list we can easily understand how that individual commit separates itself from the whole.


--- 

**[⬆ Back to Top](#toc)**

---

<a name="conventional-commits"></a>
<a name="2.2"></a>
### 2.2 Committing Conventionally

So now that we have discussed when, lets briefly discuss the how of 'Being a good Committer'. As we just discussed, it starts with a good small commit *message*. The message (sometimes called description) is the fundamental part of a commit (*outside of the code of course*). The following section pertains to the message included with a commit only. 


<a name="small-concise"></a>
<a name="2.2.1"></a>
#### 2.2.1 Small == Concise, Small != Short

When you write a commit descriptions it should be as concise but explicit as possible to describe the action that was performed. Without a good commit description, it is incredibly difficult to glance and understand changes. As we discussed above, because we are making small commits it should be very easy to be explicit in your commit messages without being verbose. However, do not make your messages so short you cannot describe what was done. 

> ###### There’s a little gray area in there. That’s where you operate.
> *Tony Stark*


<a name="versions-and-commits"></a>
<a name="2.2.2"></a>
#### 2.2.2 The Version to Commit Interaction

The next component is a framework on top of commit descriptions that helps provide more details uniformly: Conventional Commits. But before we get there, lets take a detour through Semantic Versioning. 

I hear you: *"How do commits have anything to do with Versioning?"* 
Answer: **Commits and Versions are directly related**. Commits contribute to versions *(duh)*, so having a history of how that version is generated is incredibly important for development teams. 

The version strategy we use (as do many) is called `“Semantic Versioning”`.  The idea behind Semantic Versioning is that "version numbers and the way they change convey meaning about the underlying code and what has been modified from one version to the next". *In short*, a semantic version number is any number that follows the format:

> MAJOR.MINOR.PATCH (v1.21.5, 00.03.05-alpha, 3.52.0-build1)


Where each item represents a set of changes that have different meanings: 
<ul>
    <li> `MAJOR` version when you make changes that older versions would be incompatible with (often called a "BREAKING CHANGE" due to the nature of compatibility) </li>
    <li> `MINOR` version when you add functionality in a backwards compatible nature </li>
    <li> PATCH version when you make backwards compatible bug fixes and tweaks</li>
    <li> Additional labels for pre-release & build flags available as post-fix items so long as version core matches convention </li>
</ul>

**Note**: Teams may choose to call these values a variety of different terms (Breaking.Release.Feature, Release.Feature.Fix, etc). The point is **all** version numbers that are `"Semantic"` follow the `number.number.number` protocol.

**Note**: We often shorten the name Semantic Versioning to: 'SemVer' for ease of use. You can read more about SemVer [here](https://semver.org/).


<a name="conventional-framework"></a>
<a name="2.2.3"></a>
#### 2.2.3 The Conventional Commit Framework

Okay so get to the point John, what does semantic versioning have to do with how I commit? Well it turns out that if we write our commits **correctly**, we can automate the entire release process to generate the release version for us. Because our tools have access to both our code *and* the messages we wrote when we submitted them, we can structure our commits in way that leverages the power of automation. 

**Enter:** Conventional Commits.

Conventional Commits is a community specification that provides a set of rules for creating an explicit commit history on top of your regular commit messages. This system primarily allows for the use of automated tooling that integrates with your code base, but also provides an easily indexable history of changes that can easily be read by a human but has 4 primary benefits:
<ol>
    <li> Allows for automatic generation of accurate and detailed ChangeLogs and Release Notes</li>
    <li> Allows for automated system to determine and implement Semantic Versioning bumps that is influenced by the commits themselves (meaning your versioning is smart and contextual)</li>
    <li> Communicates the nature of changes to teammates and clients</li>
    <li> Helps to automatically trigger builds and releases to ease burden of production building</li>
</ol>


<a name="conventional-structure"></a>
<a name="2.2.3.1"></a>
##### 2.2.3.1 Conventional Commit Structure

So how do we add Conventional Commits to our messages? Lets first understand the structure of a 'Conventional Commit':

```sh
<type>[optional scope]: <description>

[optional body paragraph]

[optional footer(s)]
```

This structure contains a few standard elements that communicate the intent of changes:
<ol>
    <li> type: indicates a commit of the type (see type table below for type descriptions)</li>
    <li> optional scope: provides additional contextual information for the specific item being worked on</li>
    <li> description: standard commit message written as discussed in part 2.2.1</li>
    <li> optional body: a free-form space that adds additional information that can consist of any number of newline separated paragraphs or lists</li>
    <li> optional footers: a section following the git-trailers format that provides specific details appended to the commit</li>
</ol>

<a name="conventional-big3-types"></a>
<a name="2.2.3.2"></a>
##### 2.2.3.2 The 'Big Three' Types

Conventional commits rely on three standard types to integrete with our SemVer system: fix, feat, and BREAKING (or the `!` modifier):
<ul>
    <li>fix: a commit of the type `fix:` represents a patch in the code, and directly correlates to the `PATCH` number in the SemVer </li>
    <li>feat: a commit of the type `feat:` represents the introduction of a new feature into the code, and directly correlates to the `MINOR` number in the SemVer </li>
    <li> BREAKING: a commit that has a *footer* with `BREAKING CHANGE:` or has a `!` appended to the type/scope flag introduces a breaking change, and directly correlates to the `BREAKING` number in the SemVer. *Note*, a breaking change can be part of commits of any type.</li>
</ul>


<a name="2.2-examples"></a>
#### 2.2 Examples
Below are some examples of various 'Conventional Commits' with all of the various components and flags you could use.

##### 2.2e1 Basic message with no body/footer
```sh
docs: correct spelling of CHANGELOG
```

##### 2.2e2 Message with additional scope flag
```sh
feat(lang): add Polish language
```

##### 2.2e3 Message with `!` to include breaking change
```sh
feat!: send an email to the customer when a product is shipped
```

##### 2.2e4 Message with additional scope flag
```sh
feat(lang): add Polish language
```

##### 2.2e5 Commit with description and footer
```sh
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

> *Notice how this footer includes the BREAKING CHANGE type, footers without BREAKING should follow the `git-trail` specification of `token: Value`.
Example: `Reviewed-by: Murwin`*

##### 2.2e6  Commit message ith multi-paragraph body and footers
```sh
fix: prevent racing of requests

Introduce a request id and a reference to latest request. Dismiss
incoming responses other than from latest request.

Remove timeouts which were used to mitigate the racing issue but are
obsolete now.

Reviewed-by: Z
Refs: #123
```

> *Notice* how this message included a body written in free-form paragraph to provide a little context to a complex feature introduction. This is totally fine, but our rule of 'concise' still holds. 


<a name="flag-table"></a>
<a name="2.2.4"></a>
#### 2.2.4 Table of valid `<type>` flags

| Flag     | Description |
| ----------- | ----------- |
| fix     | patch / fix for a code-related bug or issue      |
| feat   | introduction of a new feature     |
| build   | updates to the build process or supporting materials       |
| ci   | changes in our ci configuration files and supporting material       |
| cd   | changes in our cd configuration files and supporting material        |
| docs   | documentation only changes (does not include changes to code for auto-docs)       |
| style   | updates to the styling and display of the code       |
| refactor   | code change that neither fixes a bug, or adds a feature       |
| perf   | code improvements that improve performance of the application     |
| test   | adding missing tests or correcting existing tests       |



<a name="additional-style-rules"></a>
<a name="2.2.5"></a>
#### 2.2.5 Additional commit style rules

The following rules provide more examples of the various properties of conventional commits.

##### 2.2.5e1 Type-Enum: Ensure there is always a *valid* type included in your commit messages
```sh
"foo: some message" # bad
"fix: some message" # good
```

##### 2.2.5e2 Type-Case: Ensure your type is in `lower-case` value
```sh
"FIX: some message" # bad
"fix: some message" # good
```

##### 2.2.5e3 Type-Empty: Ensure your type is never empty
```sh
": some message" # bad
"fix: some message" # good
```

##### 2.2.5e4 Scope-Case: Ensure your scope is in `lowe-case' value
```sh
"fix(SCOPE): some message" # bad
"fix(scope): some message" # good
```

##### 2.2.5e5 Subject-Case: Ensure your subject message is in either `lower-case` or `pascal-Case`
```sh
"fix(SCOPE): Some message" # bad
"fix(SCOPE): Some Message" # bad
"fix(SCOPE): SomeMessage" # bad
"fix(SCOPE): SOMEMESSAGE" # bad
"fix(scope): some message" # good
"fix(scope): some Message" # good
```

##### 2.2.5e6 Subject-Empty: Ensure your subject message is never empty
```sh
"fix: " # bad
"fix: some message" # good
```

##### 2.2.5e7 Subject-Full-Stop: Ensure your subject message ends with a value and not a `.`
```sh
"fix: some message." # bad
"fix: some message" # good
```

##### 2.2.5e8 Header-Length: Ensure your header message is not too long
```sh
"fix: some message that is way too long and breaks the line max-length by several characters" # bad
"fix: some message" # good
```

##### 2.2.5e9 Footer-Leading-Blank: If you include a footer, it should always have a leading blank line
```sh
"fix: some message
BREAKING CHANGE: It will be significant" # bad


"fix: some message 

BREAKING CHANGE: It will be significant" # good
```

##### 2.2.5e10 Footer-Trailers: If you include a footer trailer, it should follow github specification
```sh
"fix: some message

This is my footer, it has information" # bad


"fix: some message 

RefID: Proj-110" # good
```

##### 2.2.5e11 Footer-Length: Ensure your footer message has appropriate number of characters per line
```sh
"fix: some message
BREAKING CHANGE: footer with multiple lines has a message that is way too long and will break the line rule 
'line-max-length' by several characters" # bad


"fix: some message 

BREAKING CHANGE: footer with multiple lines
but still no line is too long" # good
```

##### 2.2.5e12 Body-Leading-Blank: If you include a body, it should always have a leading blank line
```sh
"fix: some message
body" # bad


"fix: some message

body"   # good
```

##### 2.2.5e13 Body-Length: If you include a body, ensure it has appropriate number of characters per line
```sh
"fix: some message

body with multiple lines
has a message that is way too long and will break the line rule 'line-max-length' by several characters" # bad

"fix: some message

body with multiple lines
but still no line is too long" # good
```


<a name="resources"></a>
<a name="2.2.6"></a>
#### 2.2.6 Resources

- [How big to make a single commit? [StackOverflow]](https://softwareengineering.stackexchange.com/questions/206979/how-big-should-a-single-commit-be/206984#206984)
- [Why you should write small Git commits [Medium]](https://betterprogramming.pub/why-you-should-write-small-git-commits-c9a042737aa6)
- [Conventional Commit Specification](https://www.conventionalcommits.org/en/v1.0.0/#summary)
- [Semantic Versioning Protocol](https://semver.org/)
- [Conventional Commit Lint Rules (inspired our rules)](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional)
- [Angular Conventional Commit Type & Scope Specification](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)
- [Conventional Git Messages & Linting](https://medium.com/rupesh-tiwari/conventional-git-commit-messages-and-linting-76e1fbb9e14a)
- [Git-Trailers specification](https://git-scm.com/docs/git-interpret-trailers)



<a name="conclusion"></a>
<a name="2.3"></a>
#### 2.3 Conclusion

And thats it! You now know how to not only contribute to our code through your commits, but how to do so in a standardized and effective way that enables us to integrate automated tooling into our dev-cycle without breaking convention. 

Writing good commits not only ensures a helpful paper-trail for you and your team-mates, but removes complexity, confusion, and mistakes in understanding our code history. 

**GO FORTH AND BE A GOOD COMMITTER!** 



--- 

**[⬆ Back to Top](#toc)**

---