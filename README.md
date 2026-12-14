# Yunuscan Oruk

I write Python tools. Lately I’ve been working on a question that comes up when
you maintain an MCP server. If you change a tool, **whose code breaks?**

## [stillfits](https://github.com/creativedictatr/stillfits)

Say you lower a search tool’s page limit from 100 to 20. The sidebar asks for
five results. The nightly export asks for fifty.

Give stillfits both versions of the schema and those two calls. It tells you
which caller needs attention.

```json
{
  "checked": 2,
  "regressions": [
    {
      "id": "nightly-export",
      "tool": "search",
      "reason": "maximum"
    }
  ]
}
```

The check runs locally, without sending either request.
[Try the two-call example](https://github.com/creativedictatr/stillfits#try-the-example)
or [use a real MCP catalog](https://github.com/creativedictatr/stillfits/blob/main/examples/README.md).

## Three other things you can try

**[Look up a package advisory](https://github.com/creativedictatr/advishelf).**
The MCP server keeps each source attached to its answer. You can also export
all seven tool definitions and inspect them offline with stillfits.

**[Catch a missing check across repositories](https://github.com/creativedictatr/filepact).**
A project can have a verification script and still be missing the particular
entry your team expects. [Watch the 45-second terminal example](https://raw.githubusercontent.com/creativedictatr/filepact/main/docs/walkthrough.mp4).

**[Find a missing month](https://github.com/creativedictatr/meterfolio).**
If a quarterly CSV ends in February, what happened in March? Give the ledger
the expected dates. It shows which sites have no reading and keeps those
cells separate from measured zeroes. [Türkçe kullanım](https://github.com/creativedictatr/meterfolio/blob/main/README.tr.md).

I also have a [pharmacy finder prototype](https://github.com/creativedictatr/nobette).
Confirm opening details before travelling.

## Found a case I missed?

A small example helps. Open an issue in the relevant repository with the
input you expected to work and what happened instead. Replace private data
with made-up values. For security reports, use the project's reporting policy.

## Türkçe

MCP araçları ve küçük işletmeler için Python yazıyorum. Son projem
[stillfits](https://github.com/creativedictatr/stillfits), bir aracın girdi kuralları
değiştiğinde hangi eski çağrıların bozulacağını gösteriyor. Denemek için
sunucuya bağlanmak veya API anahtarı girmek gerekmiyor.
