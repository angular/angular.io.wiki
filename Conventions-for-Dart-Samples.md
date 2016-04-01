<!--
  * NOTE: Check tables and code blocks for accurate conversion.
-->

This page describes our conventions for Dart samples on angular.io and in other
places that feature Angular 2 & Dart.

**Contents**

* [Guidelines](#guidelines)
  * [Use the stagehand web-angular template](#use-the-stagehand-web-angular-template)
    * [Omit .gitignore](#omit-gitignore)
    * [Add .analysis_options](#add-analysis_options)
    * [Test with (but don’t commit) web/styles.css](#test-with-but-dont-commit-webstylescss)
    * [Don’t add LICENSE, README, and other non-essential files](#dont-add-license-readme-and-other-non-essential-files)
  * [Follow the structure of the TypeScript example (mostly)](#follow-the-structure-of-the-typescript-example-mostly)
    * Keep #docregion comments
    * Import the same files
    * Which files go where?
      * web
      * test
      * lib
  * [Follow the guidelines in Effective Dart](#follow-the-guidelines-in-effective-dart)
    * Use alphabetical import order
    * Use lowercase_underscore_separation in filenames
    * Run dartfmt on all your code
      * Readability
      * Line length
  * [Quote consistently](#quote-consistently)
    * Use single quotes in Dart code*
    * Use double quotes in HTML
  * [Use consistent spacing](#use-consistent-spacing)
    * In inline templates
    * In HTML & templates
  * [Tell your reviewers about Dart differences from TS](#tell-your-reviewers-about-dart-differences-from-ts)
* [TODO](#todo)

# Guidelines

The [template-syntax example](https://github.com/angular/angular.io/tree/master/public/docs/_examples/template-syntax/dart), complex as it is, is probably a good one to emulate. It’s the only one (as of
3/1) that has a good .analysis\_options file.

## Use the stagehand web-angular template

[https://github.com/google/stagehand/tree/master/templates/web-angular](https://github.com/google/stagehand/tree/master/templates/web-angular)

If you use WebStorm, you can choose this template whenever you create a new
project.

> Has the stagehand template fallen behind the current release? Do you disagree
> with something it does? Please submit an issue or, better yet, a pull request!
> The template is used by IDEs such as WebStorm, so improvements to the template
> benefit a wide audience.
>
> Improvements we should probably make:
>
> * add `<meta name="viewport" ...>` to the index.html header, like angular.io has in all its TS examples
> * add web/styles.css


### Omit .gitignore

TypeScript has it only because of build cruft.

### Add .analysis\_options

Use the [template-syntax .analysis\_options file](https://github.com/angular/angular.io/blob/master/public/docs/_examples/template-syntax/dart/.analysis_options) as a template. This file will help the analyzer make sure your example
declares return types, annotates overrides, and more.

(To avoid cluttering the published sample, [dart-doc-syncer](https://github.com/angular/dart-doc-syncer) will not put this file in the sample’s repo.)

### Test with (but don’t commit) web/styles.css

Your app should look like the equivalent TS app, so you should test with
web/styles.css, which you can copy from [styles.css](https://github.com/angular/angular.io/blob/master/public/docs/_examples/styles.css).

But don’t add web/styles.css to the angular.io repo. [dart-doc-syncer](https://github.com/angular/dart-doc-syncer) will copy [styles.css](https://github.com/angular/angular.io/blob/master/public/docs/_examples/styles.css) to the sample’s repo.

### Don’t add LICENSE, README, and other non-essential files

They’re already covered by the site license and the docs.

## Follow the structure of the TypeScript example (mostly)

On angular.io, the docs include code from the samples, so writing the docs is hell unless
the # of files and the #docregions they contain are exactly the same as the
TypeScript versions. We do modify the files’ names and locations, but
minimally.

Here’s a comparison of the files for [user-input](https://github.com/angular/angular.io/tree/master/public/docs/_examples/user-input).

<table>
 <tr>
    <td>TypeScript file</td>
    <td>Dart file</td>
 </tr>
 <tr>
    <td>index.html<br>styles.css<br>(none)</td>
    <td><strong>web/</strong>index.html<br>(none)<br>pubspec.yaml</td>
 </tr>
 <tr>
    <td>.gitignore<br>example-config.js<br>onplnkr.json</td>
    <td>(none)<br>(none)<br>(none)</td>
 </tr>
 <tr>
    <td>
      <strong>app/</strong>app.component.html<br>
      <strong>app/</strong>app.component.ts<br>
      <strong>app/</strong>click-me.component.ts<br>
      <strong>app/</strong>click-me2.component.ts<br>
      <strong>app/</strong>keyup.components.ts<br>
      <strong>app/</strong>little-tour.component.ts<br>
      <strong>app/</strong>loop-back.component.ts<br>
      <strong>app/</strong>main.ts</td>
    <td><strong>lib/</strong>app_component.dart<br>
      <strong>lib/</strong>app_component.html<br>
      <strong>lib/</strong>click_me_component.dart<br>
      <strong>lib/</strong>click_me_component_2.dart<br>
      <strong>lib/</strong>keyup_components.dart<br>
      <strong>lib/</strong>little_tour_component.dart<br>
      <strong>lib/</strong>loop_back_component.dart<br>
      <strong>web/</strong>main.dart</td>
 </tr>
</table>



For details about the TypeScript structure, see [Angular 2 Naming Conventions and Structure](https://docs.google.com/document/d/18jky3IY7wfa3D2Vh-5qEG7N8e-ROHxqj031FWovT5BA/edit).

### Keep #docregion comments

`#docregion` and `#docplaster` comments are needed for importing the code into the
chapters. Avoid unnecessary changes to code that’s inside a `#docregion`.

### Import the same files

We used to say import angular2/<strong>angular2</strong>.dart, not angular2/core.dart or other subsets. Because Dart has tree shaking!
But Miško says, “For consistency we should recommend that TS and Dart have the
same imports. There are some issues about Mirrors, and code gen which will be
easier with more fine grained imports.”

Don’t use <code>show</code>.

For example, say you’re converting a TypeScript file that has these imports:


```
import {Component, AfterViewInit, ElementRef, OnInit, QueryList, ViewChildren}
from 'angular2/core';
import {NgForm} from 'angular2/common';

import {Hero} from './hero';
import {HeroDetailComponent, BigHeroDetailComponent} from
'./hero-detail.component';
import {MyClickDirective, MyClickDirective2} from './my-click.directive';
```
The corresponding Dart file should have these imports:


```
import 'package:angular2/common.dart';
import 'package:angular2/core.dart';

import 'hero.dart';
import 'hero_detail_component.dart';
import 'my_click_directive.dart';
```
### Which files go where?

#### web

The application entry-point and its assets: main.dart, index.html, styles.css

#### test

Testing code. We don’t have much yet.

#### lib

Everything else. (Keeping the majority of files under lib/ makes apps more
testable.)

  * Don’t use subdirectories unless the TS version does.
Components, services, and
directives have suffixes instead of being in their own subdirectories.
Examples: blah<strong>\_component</strong>.dart, blab<strong>\_service</strong>.dart, blob<strong>\_directive</strong>.dart
  * Share names between related Dart, HTML, & CSS files.
E.g.: <strong>blah\_component.dart</strong>, <strong>blah\_component.html</strong>, <strong>blah\_component.css</strong>.

## Follow the guidelines in Effective Dart

[dartlang.org/effective-dart/](https://www.dartlang.org/effective-dart/)

Also: Don’t use <code>library</code> directives. We don’t need ‘em any more! More info: [Creating Library Packages](https://www.dartlang.org/tools/pub/create-library-packages.html).

### Use alphabetical import order

[https://www.dartlang.org/effective-dart/style/#ordering](https://www.dartlang.org/effective-dart/style/#ordering)

In Atom, you can do this using Ctrl+Shift+o ([https://github.com/dart-atom/dartlang/blob/master/keymaps/atom-dart.cson#L57](https://github.com/dart-atom/dartlang/blob/master/keymaps/atom-dart.cson#L57)).

In WebStorm or IntelliJ, you can alphabetize everything in the file, but
there’s no way to alphabetize just the imports.
[PENDING: We should file and link to a feature request to allow alphabetizing imports.]

Also, use relative paths when importing from lib to lib.

Example:


```
import 'dart:libname';
import 'dart:libname_thats_alphabetically_later';

import 'package:packagename/filename.dart';
import 'package:packagename/filename_thats_alphabetically_later.dart';
import 'package:packagename_thats_alphabetically_later/filename.dart';

import '../superdir/path/to/filename.dart';
import '../superdir2/path/to/filename.dart';
import 'filename.dart';
import 'some_other_filename.dart';
import 'subdir/filename.dart';
import 'yet_another_filename.dart';
```

### Use lowercase\_underscore\_separation in filenames

File (and directory) names should be lowercase (a-z0-9) and use only
underscores (\_) to separate words, up until the final suffix (which is
dot-separated, as usual). Don’t use spaces in filenames.

Examples:

  * app.component.html -> app\_component.html
  * hero-detail.component.ts -> hero\_detail\_component.dart

### Run [dartfmt](https://github.com/dart-lang/dart_style#using-dartfmt) on all your code

Don’t modify dartfmt’s output unless it’s unreadable or expands the sample too
much vertically.

angular.io uses the default 80-character line length. dartlang.org uses 70
characters/line.

Here’s an example of running dartfmt when you want 70 characters/line:

```
dartfmt -w -l 70 path/to/file.dart   # formats file.dart (70 chars/line)
```

Alternatively, specify a directory path, which makes dartfmt format all the
.dart files under that directory.

```
dartfmt -w path    # formats every .dart file in path, path/to, etc.
                   # (without -l, this has 80 chars/line)
```

#### Readability

If dartfmt’s output is hard to read or uses too much space vertically, fix it
in your code. Then tell Kathy about the problem and where it occurred, so she
knows not to use dartfmt on that file.

[PENDING: put example here]

#### Line length

Reduce string length, if necessary, to reduce the length of included lines to
80 (or less). dartfmt can’t do this for you. Here’s an example of a line that I
reduced from 90 (not counting indentation) to 62.


```
// OLD
    drive() => '$description car with ${engine.cylinders} cylinders and ${tires.make} tires.';

// NEW
    drive() => '$description car with '
        '${engine.cylinders} cylinders and ${tires.make} tires.';
```
## Quote consistently

### Use single quotes in Dart code\*


```
  main() {
    print('Hello Angular!');
  }
```
\*The exception: It’s OK to use double quotes in strings that contain single
quotes, to avoid escaping the single quote. Example: <code>"I'm OK"</code>

### Use double quotes in HTML

In both Dart and HTML files, use double quotes for HTML.


```
  @Component(
    selector: 'my-app',
    template: '''
      <h2>My favorite hero is: {{myHero.name}}</h2>
      <p *ngIf="heroes.length > 3">There are many heroes!</p>''')
```
## Use consistent spacing

### In inline templates

We haven’t done this consistently before, but let’s indent inline templates 2
spaces, compared to the <code>template: '''</code> line above them. For example:

  <code>@Component(</code>


```
    selector: 'my-app',
    template: '''
      <h1>{{title}}</h1>
      <h2>My favorite hero is: {{myHero}}</h2>''')
```
### In HTML & templates

<table>
 <tr>
    <td><strong>Do this</strong></td>
    <td><strong>NOT this</strong></td>
    <td><strong>Explanation</strong></td>
 </tr>
 <tr>
    <td>
<pre class=prettyprint>
{{something}}</pre></td>
    <td>
<pre class=prettyprint>
{{ something }}</pre></td>
    <td>
Don’t put spaces between the moustaches and their contents.</td>
 </tr>
 <tr>
    <td>
<pre class=prettyprint>
&lt;div>
  2-space indent
&lt;/div></pre></td>
    <td class="tab0">
<pre class=prettyprint>
&lt;div>
    4 spaces
    or tab
&lt;/div></pre></td>
    <td>
</pre>

Use <strong>2-space indents in HTML</strong> (4 spaces for continuations), just as in Dart. Don’t use tab characters. To
set this up in WebStorm, use <strong>Preferences > Editor > Code Style > HTML</strong>.</td>
 </tr>
</table>

## Tell your reviewers about Dart differences from TS

It’s important that we (1) use Dart well and (2) tell Dart developers about any
gotchas and differences from TS.

Please make notes about:

  * What surprised you when you wrote/translated the app?
  * What was really awkward in Dart but not in TS, or vice versa?
  * What code/techniques did you use that were especially cool or horrible?
  * What did you want/have to change when translating from TS, and why?

# TODO

  1. Edit the [web-angular template](https://github.com/google/stagehand/tree/master/templates/web-angular), so that it perfectly adheres to these guidelines.
  2. Ditto with [user-input](https://github.com/angular/angular.io/tree/master/public/docs/_examples/user-input).
  3. Ditto with the rest of the existing samples.
