This is a lightweight [mustache](https://mustache.github.io) renderer for Dart. It is [2.035-17.798x faster][comparison]<sup>1</sup> than [mustache4dart](https://github.com/valotas/mustache4dart), and provides the ability to cache parsed templates to avoid having to read from disk and parse files on every render.

---

<sup>1</sup> These numbers are auto-generated while running `grind doc`, and are thus volatile and ballparks.

[comparison]: Comparison-of-compiled_mustache-and-mustache4dart