# XSS Practical — Six Progressive Reflection Contexts & Filter Bypasses

**Category:** Web Application Security — Cross-Site Scripting (Reflected XSS)
**Platform:** TryHackMe

## Overview

This write-up documents a six-level progressive XSS challenge, where each level reflects user input into a different HTML/JavaScript context and/or applies a different filter — requiring a distinct payload technique at every stage. The common goal throughout is triggering `alert('THM')`. The final section covers **XSS polyglots** — a single payload engineered to work across every context encountered.

## Level One — Direct HTML Body Reflection

Input is reflected directly into the page body with no surrounding tag context and no filtering.

**Payload:**
```html
<script>alert('THM');</script>
```
Since the name is reflected as raw, unescaped HTML, the `<script>` tag executes immediately as written — the simplest possible reflection case.

## Level Two — Reflection Inside an `<input>` Tag's `value` Attribute

Input is reflected inside the `value` attribute of an `<input>` tag:
```html
<input ... value="USER_INPUT">
```
A raw `<script>` payload fails here because it executes *as an attribute value string*, not as markup — the tag must be escaped out of first.

**Payload:**
```html
"><script>alert('THM');</script>
```
The leading `">`  first closes the `value="..."` attribute, then closes the `<input>` tag itself — only after that does the injected `<script>` tag become real, executable markup rather than inert attribute text.

## Level Three — Reflection Inside a `<textarea>` Tag

Input is reflected inside a `<textarea>` element — different escape mechanics from an `<input>`, since `<textarea>` content is treated as plain text until the closing tag is reached.

**Payload:**
```html
</textarea><script>alert('THM');</script>
```
`</textarea>` closes the textarea element itself so that everything following is parsed as ordinary page markup, allowing the subsequent `<script>` tag to execute.

## Level Four — Reflection Inside Existing JavaScript Code

Input is reflected directly inside an existing `<script>` block's code (e.g. as a variable assignment), rather than inside HTML markup at all.

**Payload:**
```javascript
';alert('THM');//
```
**Breakdown:**
- `'` — closes the string literal that the server was using to hold the submitted name, ending that JS string early.
- `;` — terminates the (now broken-out-of) statement, allowing a fresh statement to begin.
- `alert('THM');` — the actual injected payload.
- `//` — turns everything remaining on that line into a comment, preventing the rest of the original (now syntactically broken) JavaScript from causing a script error that would block execution.

## Level Five — Keyword Filter Stripping "script"

The literal word `script` is filtered/removed from submitted input before reflection, defeating a direct `<script>` tag.

**Bypass — nested keyword trick:**
```html
<sscriptcript>alert('THM');</sscriptcript>
```
**Why this works:** the filter removes the substring `script` **once**, from the middle of the nested string, leaving behind:
```
Original:  <sscriptcript>...
Removed:   <s[script]cript>...   (the bracketed portion is stripped)
Remaining: <script>...
```
Because the filter doesn't re-scan its own output after stripping, nesting the blocked keyword so that removing the inner occurrence reassembles the real tag defeats a single-pass filter completely.

## Level Six — Character Filtering (`<` and `>` Stripped) Inside an `<img>` Tag

Reflection occurs inside an `<img>` tag's `src` attribute, but this time the filter strips the literal `<` and `>` characters — meaning the previous "escape and inject a new tag" approach (Level Two's technique) is structurally impossible here, since no new tag can be formed without those characters.

**Bypass — using the existing tag's own event-handler attributes instead of injecting a new tag:**
```html
/images/cat.jpg" onload="alert('THM');
```
Rather than trying to break out of the `<img>` tag, this payload **stays inside it**: it closes the `src` attribute's quote early, then adds a new `onload` attribute to the *same, already-permitted* `<img>` element. The `onload` event fires automatically once the referenced image finishes loading, executing the JavaScript with no need to ever type a forbidden `<` or `>` character.

## XSS Polyglots — One Payload, Every Context

An **XSS polyglot** is a single string engineered to simultaneously escape multiple different attribute/tag contexts and bypass common filters — meaning the same payload can work across all six levels above without needing to be tailored per-context.

```
jaVasCript:/*-/*`/*\`/*'/*"/**/(/* */onerror=alert('THM') )//%0D%0A%0d%0a
```

This combines several tricks at once: mixed-case `jaVasCript:` to dodge naive case-sensitive protocol filters, multiple comment-delimiter styles (`/* */`, backticks) to neutralize whichever quoting context it lands in, and an `onerror` handler as a fallback execution trigger — covering HTML-attribute breakout, JS-string breakout, and event-handler injection in one payload.

## Key Takeaways

- **The correct payload is entirely determined by the reflection context, not by the vulnerability class.** The underlying bug (unescaped reflection) is identical across all six levels — only the technique needed to reach executable JavaScript changes based on *where* in the HTML/JS the input lands.
- **Filters that remove a keyword/character in a single pass are reliably defeated by nesting the blocked pattern** (Level Five) — this is the exact same class of bypass seen in file-inclusion filter evasion, underscoring that "strip the bad pattern once" is a weak, generalizable-to-break defense across vulnerability classes.
- **When tag-breakout characters (`<`, `>`) are filtered, pivoting to an existing tag's own attributes (event handlers like `onload`, `onerror`) is often still viable** — the payload doesn't need to create new markup if it can piggyback on markup that's already permitted.
- **Polyglots exist precisely because real-world reflection contexts are unpredictable** — a single well-engineered payload that handles several contexts and filter types at once is far more efficient for initial testing than manually tailoring a payload per injection point.

## Mitigation

- **Context-aware output encoding** is the only complete fix: encode for HTML body, HTML attribute, JavaScript string, and URL contexts differently and explicitly, rather than applying one blanket filter everywhere.
- Never rely on keyword blacklisting (stripping `script`, `<`, `>`) as the primary defense — as shown, single-pass stripping and attribute-based alternatives both defeat it; use allow-listing and proper encoding instead.
- Implement a strict **Content-Security-Policy (CSP)** disallowing inline scripts and inline event handlers, which would block both the `<script>` injection and `onload`/`onerror` handler-based payloads even if the underlying reflection bug exists.
- Set the **`HttpOnly`** flag on session cookies so that even a successful XSS cannot read them via `document.cookie`.
- Use templating engines/frameworks with **automatic, context-aware escaping by default** (e.g. React's JSX escaping, Django's auto-escape) rather than manually constructing HTML strings server-side.

## Tools Used

- Browser Developer Tools — inspecting page source to identify the exact reflection context at each level
- Manual payload crafting — tag-breakout, JS-string-breakout, keyword-filter bypass, attribute-based event-handler injection, and polyglot construction

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
