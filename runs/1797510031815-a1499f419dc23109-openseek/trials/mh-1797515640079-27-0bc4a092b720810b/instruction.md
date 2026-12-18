# Missing `render_to_string()` API for rendering static HTML without a DOM

I'm using `rabbita` 0.17.1 and want to generate static HTML from `@html` elements without requiring a browser or DOM. However, `render_to_string()` isn't available in the published library.

I'd expect to be able to serialize an HTML tree directly to a string, for example:

```moonbit
@html.div(title="\"<&>'", "<script>alert(1)</script> & 文本").render_to_string()
```

Expected output:

```html
<div title="&quot;&lt;&amp;&gt;&#39;">&lt;script&gt;alert(1)&lt;/script&gt; &amp; 文本</div>
```

The static HTML output should also handle the following cases:

- **Escaping:** Escape special characters in text and attribute values while preserving Unicode characters.
- **Form values:** Preserve input values and render a textarea's explicit `value` as its escaped text content, taking precedence over any supplied child text.
- **Boolean attributes:** Include enabled attributes such as `checked=true` and omit disabled ones such as `disabled=false`.
- **Event handlers:** Omit event handlers such as `on_input` from the serialized markup.
- **Void elements:** Render elements such as `<input>` without a closing tag.
- **Memoized children:** Keep memoized children lazy until rendering, evaluate each once per render call, and preserve their position relative to sibling elements.

This would allow me to reuse existing Rabbita HTML components for static page generation without a browser runtime.

---
Repository: moonbit-community/rabbita (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
