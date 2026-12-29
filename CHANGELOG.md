# Change Log

All notable changes to the "lucy-language" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## 0.9.0

- Highlight liblucy 0.18's `is(state)` and `is(key, state)`: `is` before a `(` is a function name, in guards (`guard(is(tabs, js))`, `guard(!is(live.compiling))`) and in a view's values (`aria-selected={is(js)}`, `hidden={!is(files, lucy)}`). A state or event called `is` is still a name.

## 0.8.0

- Highlight liblucy 0.15's `set:html={key}` and `ref:name`. An attribute name that starts with `on:`, `set:` or `ref:` is Lucy's, so its prefix is now a keyword (`keyword.other.attribute-prefix.lucy`) and the rest is the attribute's name. Other prefixes (`xlink:href`) are HTML's, as before.
- In an `<svg>`, a Lucy value as an attribute (`viewBox={box}`, `on:click={pick}`) was an unquoted HTML value; it is Lucy's now, as in other tags.

## 0.7.0

- Highlight `stop(key)` like the other built-in actions. A state called `stop` is still a name.
- Values in a quoted attribute's text (`class="card card--{status} {focus}"`, liblucy 0.14's mixed attributes) are checked to highlight as Lucy, literals with braces in them (`{'{'}`) included.
- A single-quoted string's closing quote had a JavaScript scope; it is Lucy's now.

## 0.6.0

- Highlight literals wherever a value goes: strings, numbers (`-1`, `2.5`), `true`, `false` and `null`, in calls, a spawn's or an invoke's block, and a view's braces.
- Highlight paths of any depth (`event.data.user.name`, `context.user.name`, `item.text`), `!` (`guard(!done)`, `hidden={!running}`), and input defaults (`input label(string) = 'Untitled'`).
- Highlight `clear(key)`, `trim(key, count)` and `append(key, each(source, spawn(...)))`, with `item`.
- A Lucy value as a tag's attribute (`title={'Say "hi"'}`, `on:click={retry}`) is highlighted as Lucy, not as an unquoted HTML value.

## 0.5.0

- Highlight views: `view { }` in a machine and `view(name) { }` in a state. The markup is highlighted as HTML, and its `{key}` and `{part(name)}` values as Lucy.

## 0.4.0

- Highlight `append(key, spawn(...))` and `remove(key, value)`.

## 0.3.1

- Highlight the data of a send: `send(parent, removed, self)`.

## 0.3.0

- Highlight input declarations: `input name` and `input name(Type)`.
- Highlight the values in a spawn's block: `event.data`, `context.key`, `self` and `parent`.

## 0.2.0

- Highlight event declarations: `event name` and `event name(Type)`.
- Highlight action, guard, context and invoke names that have digits or underscores.

## 0.1.0

- Initial release
