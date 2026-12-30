# XmlBeef

An XML 1.0 (Fifth Edition) + Namespaces parser and writer for the
[Beef programming language](https://www.beeflang.org/), built for reading data formats such as SVG
and structured configuration fast, strictly, and with located diagnostics.

- **Spec-compliant.** Passes the W3C XML Conformance Test Suite (XML 1.0 Fifth Edition +
  Namespaces: 957/957 accepted, 950/951 rejected with golden messages, 262/262 canonical outputs)
  and all 2,390 SVGs from the W3C SVG 1.1 and resvg corpora — from memory and through streams.
- **Fast across every mode.** Reads documents 1.65–2.7× as fast as `roxmltree`, pulls events
  1.4–2.7× as fast as `quick-xml` (the fastest reader on every input in our 24-library comparison),
  and binds typed `[XmlObject]` models at 139.7 MB/s on `osm.xml` ([Performance](#performance)).
- **Format-preserving edits and encodings.** With `XmlMetadataMode.PreserveStyle`, documents
  round-trip byte for byte in their original encoding (UTF-8, UTF-16, UTF-32, and the WHATWG
  single-byte encodings), regenerating only what you edit while keeping comments, formatting,
  quoting, and entity references.
- **Compile-time typed mapping.** `[XmlObject]` generates reading and in-place writing for classes
  and structs at compile time, with namespaces, polymorphic `[XmlChildren]`, five `[XmlMap]`
  dictionary shapes, and custom converters.
- **Located errors and source positions.** Parse errors carry `file:line:column`;
  `XmlMetadataMode.Positions` records source ranges on every node and attribute, and
  `CollectErrors` reports every well-formedness error in one pass for editors and linters.
- **Safe on untrusted input.** Internal DTD subsets are bounded against billion-laughs expansion
  (depth, total bytes, amplification ratio), external entities are never opened, and nesting, name,
  text, attribute, and stream token sizes are all capped by default.

The sibling of [TomlBeef](https://github.com/mdsitton/TomlBeef),
[KdlBeef](https://github.com/mdsitton/KdlBeef), [JsonBeef](https://github.com/mdsitton/JsonBeef)
and [YamlBeef](https://github.com/mdsitton/YamlBeef), built on
[FormatCore](https://github.com/mdsitton/FormatCore). See
[docs/architecture.md](docs/architecture.md) and [docs/status.md](docs/status.md).

## Installation

Add XmlBeef to your workspace and to the project that uses it (a local `{Path = "../XmlBeef"}`
works too):

```toml
# BeefSpace.toml
[Projects]
MyApp = {Path = "."}
XmlBeef = {Git = "https://github.com/mdsitton/XmlBeef.git"}
```

```toml
# BeefProj.toml
[Dependencies]
corlib = "*"
XmlBeef = {Git = "https://github.com/mdsitton/XmlBeef.git"}
```

BeefBuild fetches [FormatCore](https://github.com/mdsitton/FormatCore) automatically on the first
build. Linux x64 and Windows x64 are both tested.

## Quick start

Given an SVG icon (`icon.svg`) using XML namespaces and embedded styles:

```xml
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 64 64" width="64" height="64">
  <style type="text/css">
    .accent { fill: #5ab4ff; }
  </style>
  <defs>
    <path id="badge" d="M 8 8 H 56 V 56 H 8 Z"/>
  </defs>
  <g id="layer">
    <use xlink:href="#badge" class="accent"/>
    <circle cx="32" cy="32" r="12" opacity="0.9"/>
  </g>
</svg>
```

read it into an `XmlDocument`, check namespaces, extract style text, and read typed and
namespace-qualified attributes:

```beef
using System;
using XmlBeef;

const String SvgNs = "http://www.w3.org/2000/svg";
const String XLinkNs = "http://www.w3.org/1999/xlink";

let doc = scope XmlDocument();
if (doc.ReadFile("icon.svg") case .Err(let error))
{
	Console.Error.WriteLine($"{error}");            // icon.svg:4:12: ...
	return;
}

XmlNode root = doc.Root;
if (!root.IsElement || root.LocalName != "svg" || root.NamespaceUri != SvgNs)
{
	Console.Error.WriteLine("Not an <svg> document");
	return;
}

double width = root.GetDouble("width", 64);
StringView viewBox = root.GetAttribute("viewBox");
Console.WriteLine($"svg {width}px (viewBox=\"{viewBox}\")");

// Gather every <style> element in the SVG namespace
for (let style in root.Descendants.Named(SvgNs, "style"))
{
	let css = scope String();
	style.AppendInnerText(css);
	Console.WriteLine($"CSS: {css}");
}

// Walk elements under <g id="layer">
let layer = root.Find(SvgNs, "g");
if (layer.IsValid)
{
	for (let child in layer.Children.Elements)
	{
		if (child.LocalName == "use" && child.TryGetAttribute(XLinkNs, "href", let href))
			Console.WriteLine($"  use -> {href}");
		else if (child.LocalName == "circle")
			Console.WriteLine($"  circle r={child.GetDouble("r")} opacity={child.GetDouble("opacity", 1.0)}");
	}
}
```

`XmlParseError` owns nothing and needs no cleanup. In a method that returns
`Result<void, XmlParseError>`, `Try!(doc.ReadFile("icon.svg"))` propagates errors directly, as the
examples below do.

## Reading documents

`XmlDocument` reads from text (`Read(StringView)`), raw bytes (`ReadBytes(Span<uint8>)`), a `Stream`
(`Read(Stream)`), or a file (`ReadFile(StringView)`). Nodes (`XmlNode`), attributes
(`XmlAttribute`), and returned `StringView`s view the document's storage: they stay valid until the
document is cleared, read again, or deleted (and removing a node invalidates handles to it and its
subtree; check `IsValid`).

- **Chained lookups.** `node.Find("defs").Find("linearGradient").GetDouble("x1", 0)` accepts empty
  handles returned by failed `Find` calls safely and falls through to the default. Both `Find` and
  `Children.Named` / `Descendants.Named` have qualified-name overloads (`"path"`) and
  `(namespaceUri, localName)` overloads (`(SvgNs, "path")`).
- **Attributes.** Use `TryGetAttribute`, `GetAttribute`, `HasAttribute`, `TryGetInt32`/`GetInt32`,
  `TryGetInt64`/`GetInt64`, `TryGetDouble`/`GetDouble`, and `TryGetBool`/`GetBool` (XML Schema
  `true`/`false`/`1`/`0`). Unprefixed attributes are in no namespace (`NamespaceUri` is empty);
  prefixed attributes resolve through `NamespaceUri` and `LocalName`.
- **Text content.** `node.Text` returns the node's own Text and CDATA children (as a `StringView`
  when there is one piece); `node.AppendInnerText(output)` appends all Text and CDATA across every
  descendant in document order.
- **Document prolog.** `doc.DocumentNode` holds the prolog comments, processing instructions,
  `doc.DocType`, `doc.Root`, and trailing comments/PIs.

### Source positions and collecting errors

Read with `XmlMetadataMode.Positions` when your own validation needs `file:line:column` locations on
elements or individual attributes. Given `sprites.xml`:

```xml
<atlas name="ui">
  <sprite id="play" width="32" height="32"/>
  <sprite id="stop" width="-4" height="32"/>
</atlas>
```

both `XmlNode.TryGetSourceRange` and `XmlAttribute.TryGetSourceRange` return an `XmlSourceRange`
whose `ToString` formats as `source:line:column`:

```beef
let doc = scope XmlDocument();
doc.ReadConfig.MetadataMode = .Positions;
if (doc.ReadFile("sprites.xml") case .Err(let error))
{
	Console.Error.WriteLine($"{error}");
	return;
}

for (let sprite in doc.Root.Children.Named("sprite"))
{
	for (let attr in sprite.Attributes)
	{
		if (attr.Name == "width")
		{
			int32 w = 0;
			if (!sprite.TryGetInt32("width", out w) || w <= 0)
			{
				if (attr.TryGetSourceRange(let range))
					Console.Error.WriteLine($"{range}: sprite \"{sprite.GetAttribute("id")}\" needs a positive width");
			}
		}
	}
}
// sprites.xml:3:21: sprite "stop" needs a positive width
```

`ReadFile` fills `SourceName` from the file path automatically when `config.SourceName` is empty;
for in-memory input, pass `XmlReadConfig() { MetadataMode = .Positions, SourceName = "sprites.xml" }`
to `doc.Read`.

**Collecting every well-formedness error** (for editors, hot reload, and linters): enable
`CollectErrors` so the reader recovers past malformed tags and mismatches and keeps reading.
`doc.Errors` lists every error, and the parsed portion remains in `doc.Root`:

```beef
let doc = scope XmlDocument();
doc.ReadConfig.CollectErrors = true;
if (doc.ReadFile("broken.xml") case .Err)
{
	for (let error in doc.Errors)
		Console.Error.WriteLine($"{error}");
}
```

`XmlParseError.mMessage` views a per-thread buffer (or the document's storage for `doc.Errors`).
Copy `mMessage`, call `error.Detach()`, or construct an `XmlDiagnostic` when keeping errors beyond
the next failing call or past the document's lifetime.

### Encodings and read settings

XmlBeef automatically detects and transcodes UTF-8, UTF-16LE/BE, UTF-32LE/BE (by BOM or `<?xml`
byte pattern), US-ASCII, ISO-8859-1 through -16, Windows-874 and 1250 through 1258, KOI8-R/U,
IBM866, and Macintosh (154 WHATWG labels). Pass `XmlReadConfig` to configure reading:

| Setting | Default | What it does |
|---|---|---|
| `Namespaces` | on | Resolves XML Namespaces 1.0 (off: colons are plain name characters) |
| `DtdMode` | `.Internal` | `.Internal` (applies internal subset entities/defaults/notations; never opens external DTDs), `.Ignore` (checks well-formedness only), or `.Prohibit` (rejects any `<!DOCTYPE>`) |
| `MetadataMode` | `.None` | `.None`, `.Positions`, or `.PreserveStyle` |
| `CollectErrors` | off | Recovers after well-formedness errors and lists them in `doc.Errors` (up to `MaxErrors`, default 100) |
| `EncodingFallback` | `.None` | `.None` (strict UTF-8 when undeclared) or `.Windows1252` (decodes invalid undeclared UTF-8 as Windows-1252) |
| `EncodingConverter` | `null` | User callback for legacy multi-byte encodings (`Shift_JIS`, `GBK`, `Big5`, etc.) |
| `StreamBufferBytes` | `0` (64 KiB) | Buffer size for `Read(Stream)`; setting it also makes `ReadFile` stream through that buffer |

## Editing files and building documents

### Preserving formatting, comments, and encodings (`PreserveStyle`)

Read with `XmlMetadataMode.PreserveStyle` to edit a hand-written XML or SVG file without disturbing
its comments, indentation, attribute quoting, entity references, or character encoding. Given
`icon.svg`:

```xml
<!-- Studio toolbar icon -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox='0 0 24 24'>
  <path id="stroke" d="M 4 12 H 20" stroke='#5ab4ff' stroke-width='2'/>
</svg>
```

modify attributes or add nodes and write back with `doc.Write` (UTF-8 text) or `doc.WriteFile`
(writes bytes in the document's original encoding and re-checks namespace well-formedness):

```beef
using System;
using XmlBeef;

let doc = scope XmlDocument();
doc.ReadConfig.MetadataMode = .PreserveStyle;
Try!(doc.ReadFile("icon.svg"));

let path = doc.Root.Find("path");
path.SetAttribute("stroke", "#7cc4ff");             // keeps single quotes
path.SetAttribute("stroke-linecap", "round");
path.InsertElementBefore("title").SetText("Divider");

let output = scope String();
doc.Write(output);                                  // or Try!(doc.WriteFile("icon.svg"))
```

Output (`output`):

```xml
<!-- Studio toolbar icon -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox='0 0 24 24'>
  <title>Divider</title>
  <path id="stroke" d="M 4 12 H 20" stroke='#7cc4ff' stroke-width='2' stroke-linecap="round"/>
</svg>
```

Nodes also support `AddElement`, `AddText`, `AddCData`, `AddComment`, `AddProcessingInstruction`,
`InsertElementAfter`, `MoveInto`, `MoveBefore`, `MoveAfter`, `Rename`, `SetValue`, `Remove`, and
`RemoveAttribute`.

When writing bytes in a single-byte encoding (`WriteBytes` / `WriteFile`), `XmlWriteOptions.Unencodable`
chooses how characters outside that encoding are handled: `.Error` (default), `.CharacterReference`
(`&#x2713;`), `.Replace`, `.Utf8` (rewrites the file and its XML declaration as UTF-8), or
`.Custom`. For long-lived documents undergoing many edits, call `doc.Compact()` to reclaim removed
node/attribute slots and dead arena text (inspect via `doc.MemoryUsage`).

### Building a document from scratch

```beef
let doc = scope XmlDocument();
let root = doc.DocumentNode.AddElement("project");
root.SetAttribute("name", "Sandbox");
root.AddComment("Build targets");

let target = root.AddElement("target");
target.SetAttribute("platform", "Linux64");
target.AddElement("output").SetText("build/Sandbox");

let output = scope String();
doc.Write(output, .() { Indent = "  " });
```

Output (`output`):

```xml
<project name="Sandbox">
  <!--Build targets-->
  <target platform="Linux64">
    <output>build/Sandbox</output>
  </target>
</project>
```

`WriteCanonical` (and `Write(output, options)`) indents only element-only containers and never
inserts whitespace into mixed content.

## Typed mapping (`[XmlObject]`)

`[XmlObject]` generates `IXmlSerializable` for classes and structs at compile time: no reflection
tables and no runtime registration. Scalars default to attributes, `[XmlObject]` fields map to child
elements, and writing updates elements in place so `PreserveStyle` documents stay intact.

### Reading and writing objects

Given `server.xml`:

```xml
<config id="eu-1" pool-size="16" level="info" ports="80 443">
  <name>Edge Gateway</name>
  <tag>web</tag>
  <tag>tls</tag>
  <hosts>
    <host>a.example.com</host>
    <host>b.example.com</host>
  </hosts>
  <main host="10.0.0.1" port="8080">primary</main>
</config>
```

declare matching Beef types:

```beef
using System;
using System.Collections;
using XmlBeef;

enum LogLevel { Debug, Info, Warn }

[XmlObject(Naming = .KebabCase)]
class Endpoint
{
	public String Host ~ delete _;
	public int32 Port;

	[XmlText]
	public String Note ~ delete _;
}

[XmlObject(Name = "config", Naming = .KebabCase)]
class ServerConfig
{
	[XmlRequired]
	public String Id ~ delete _;

	public int32 PoolSize = 4;
	public LogLevel Level = .Info;

	[XmlAttribute]
	public List<int32> Ports ~ delete _;                // space-separated attribute: ports="80 443"

	[XmlElement]
	[XmlAlias("title")]
	public String Name ~ delete _;                      // child element: <name>...</name>

	public List<String> Tag ~ DeleteContainerAndItems!(_);

	[XmlArray(Item = "host")]
	public List<String> Hosts ~ DeleteContainerAndItems!(_);

	public Endpoint Main ~ delete _;

	[XmlIgnore]
	public int ConnectionCount;
}
```

Read, modify, and write back with `XmlSerializer`:

```beef
let cfg = scope ServerConfig();
Try!(XmlSerializer.ReadFile("server.xml", cfg));
cfg.PoolSize = 32;
cfg.Tag.Add(new String("eu"));

let output = scope String();
Try!(XmlSerializer.Write(cfg, output, .() { Indent = "  " }));
```

Written XML (`output`):

```xml
<config id="eu-1" pool-size="32" level="info" ports="80 443">
  <name>Edge Gateway</name>
  <tag>web</tag>
  <tag>tls</tag>
  <tag>eu</tag>
  <hosts>
    <host>a.example.com</host>
    <host>b.example.com</host>
  </hosts>
  <main host="10.0.0.1" port="8080">primary</main>
</config>
```

Missing required values, invalid numbers, out-of-range integers, and unknown enum cases point to the
exact source line and column (for example, `pool-size="many"` on line 1):

```
server.xml:1:19: config: pool-size: expected an integer, found `many`
```

### Updating a `PreserveStyle` document in place

Instead of rewriting a whole file from scratch, bind a `[XmlObject]` directly to a `PreserveStyle`
document's root (or any child element) with `XmlRead` and `XmlWrite`. Given `server.xml`:

```xml
<!-- Production edge config -->
<config id="eu-1"  pool-size='16'  level="info"  ports="80 443">
  <!-- Active tags -->
  <tag>web</tag>
  <tag>tls</tag>
</config>
```

update it in place:

```beef
let doc = scope XmlDocument();
doc.ReadConfig.MetadataMode = .PreserveStyle;
Try!(doc.ReadFile("server.xml"));

let cfg = scope ServerConfig();
Try!(cfg.XmlRead(doc.Root));
cfg.PoolSize = 32;
cfg.Tag.Add(new String("eu"));
Try!(cfg.XmlWrite(doc.Root));

let updated = scope String();
doc.Write(updated);                                 // or Try!(doc.WriteFile("server.xml"))
```

Written XML (`updated`) — comments, single quotes, double-space attribute separation, and untouched
nodes stay intact:

```xml
<!-- Production edge config -->
<config id="eu-1"  pool-size='32'  level="info"  ports="80 443">
  <!-- Active tags -->
  <tag>web</tag>
  <tag>tls</tag>
  <tag>eu</tag>
</config>
```

### Namespaces, polymorphic `[XmlChildren]`, and converters

Use `Namespace` on `[XmlObject]` / `[XmlName]`, `[XmlChildren]` to dispatch child elements to
subclasses by element name, and `IXmlConverter<T>` for custom value syntax such as CSS lengths.

Given `badge.svg`:

```xml
<svg xmlns="http://www.w3.org/2000/svg" xmlns:xl="http://www.w3.org/1999/xlink" width="64" xl:href="#top">
  <title>Badge</title>
  <rect id="bg" x="4" y="4" width="56px"/>
  <g id="inner">
    <circle r="12"/>
  </g>
</svg>
```

declare the converter and namespace-aware hierarchy:

```beef
struct Length
{
	public double Amount;
	public String Unit;
}

[XmlConverter(typeof(Length))]
struct LengthXml : IXmlConverter<Length>
{
	public static Result<void, XmlParseError> Read(XmlValueRef value, ref Length target)
	{
		StringView text = value.mText;
		int split = 0;
		while (split < text.Length && (text[split].IsDigit || text[split] == '.' || text[split] == '-'))
			split++;
		if (split > 0 && double.Parse(text.Substring(0, split)) case .Ok(let amount))
		{
			target.Amount = amount;
			target.Unit = text.Substring(split) == "em" ? "em" : "px";
			return .Ok;
		}
		return .Err(value.MakeError(scope $"expected a length such as 12px, found `{text}`"));
	}

	public static bool Write(Length value, String output)
	{
		XmlBind.AppendDouble(output, value.Amount);
		output.Append(value.Unit);
		return true;
	}
}

[XmlObject(Namespace = "http://www.w3.org/2000/svg")]
abstract class SvgShape
{
	public String id ~ delete _;
}

[XmlObject(Name = "rect", Namespace = "http://www.w3.org/2000/svg")]
class SvgRect : SvgShape
{
	public double x;
	public double y;
	public Length width;
}

[XmlObject(Name = "circle", Namespace = "http://www.w3.org/2000/svg")]
class SvgCircle : SvgShape
{
	public double r;
}

[XmlObject(Name = "g", Namespace = "http://www.w3.org/2000/svg")]
class SvgGroup : SvgShape
{
	[XmlChildren]
	public List<SvgShape> children ~ DeleteContainerAndItems!(_);
}

[XmlObject(Name = "svg", Namespace = "http://www.w3.org/2000/svg", Strict = true)]
class SvgDoc
{
	public double width;

	[XmlName("href", Namespace = "http://www.w3.org/1999/xlink")]
	public String link ~ delete _;

	[XmlElement]
	public String title ~ delete _;

	[XmlChildren]
	public List<SvgShape> shapes ~ DeleteContainerAndItems!(_);
}
```

Read and walk the typed tree:

```beef
let svg = scope SvgDoc();
Try!(XmlSerializer.ReadFile("badge.svg", svg));
for (let shape in svg.shapes)
{
	let rect = shape as SvgRect;
	if (rect != null)
		Console.WriteLine($"rect {rect.id}: width={rect.width.Amount}{rect.width.Unit}");
}
```

### Dictionaries (`[XmlMap]`)

`Dictionary<K, V>` fields (keyed by `String`, integer, or enum) support five XML layouts through
`[XmlMap]`, including unwrapped catch-alls (`Wrapped = false`). Given `settings.xml`:

```xml
<settings env="prod" region="eu">
  <limits>
    <int32 name="retries">3</int32>
    <int32 name="timeout">30</int32>
  </limits>
  <appSettings>
    <add key="mode" value="fast"/>
  </appSettings>
  <flags>
    <Debug>false</Debug>
    <Info>true</Info>
  </flags>
</settings>
```

bind all three shapes plus any extra attributes on `<settings>`:

```beef
[XmlObject(Name = "settings")]
class AppSettings
{
	public Dictionary<String, int32> limits ~ DeleteDictionaryAndKeys!(_);

	[XmlMap(Style = .Entries, Entry = "add", Value = "value")]
	public Dictionary<String, String> appSettings ~ DeleteDictionaryAndKeysAndValues!(_);

	[XmlMap(Style = .KeysAsNames)]
	public Dictionary<LogLevel, bool> flags ~ delete _;

	[XmlMap(Style = .Attributes, Wrapped = false)]
	public Dictionary<String, String> extra ~ DeleteDictionaryAndKeysAndValues!(_);
}
```

`XmlMapStyle.KeyValueElements` (`<entry><key>...</key><value>...</value></entry>`) and wrapped
`XmlMapStyle.Attributes` (`<sizes w="1.5" h="2"/>`) are also supported.

### Attributes and lifetimes

Field and enum names are used as declared by default (because XML vocabularies mix conventions such
as `stroke-width` and `viewBox`), or transformed via `Naming`. Supported field types are `bool`,
integers (overflow-checked), `float` and `double`, `String`, enums, converter types, nested
`[XmlObject]` classes and structs, `List<T>`, and `Dictionary<K, V>`.

| Attribute | What it does |
|---|---|
| `[XmlObject(Name = ..., Namespace = ..., Naming = ..., Strict = ...)]` | Generates `IXmlSerializable`; `Naming` is `.AsDeclared` (default), `.CamelCase`, `.PascalCase`, `.SnakeCase`, `.KebabCase`, or `.Lower` |
| `[XmlName("...", Namespace = "...")]`, `[XmlAlias("...")]` | Overrides the local name (and optional namespace); accepts older names on read and renames them on write |
| `[XmlAttribute]`, `[XmlElement]`, `[XmlText]` | Maps a scalar (or space-separated `List<scalar>`) to an attribute, child element, or the element's own text |
| `[XmlArray(Name = ..., Item = ...)]`, `[XmlChildren]` | Wraps a `List<T>` in a container element; dispatches unclaimed child elements to `[XmlObject]` subtypes |
| `[XmlMap(Style = ..., Key = ..., Entry = ..., Value = ..., Wrapped = ...)]` | Selects one of the five `Dictionary<K, V>` layouts |
| `[XmlRequired]`, `[XmlIgnore]` | Fails if absent; skips the field |
| `[XmlConverter(typeof(T))]`, `[XmlUseConverter(typeof(C))]` | Registers a converter globally for `T`, or selects one for a single field |

**Allocators and structs.** `XmlSerializer.Read`, `ReadFile`, and `XmlRead` accept an optional
`ITypedAllocator` (such as `scope BumpAllocator()`): every `String`, child object, and container
created during the read comes from that allocator (types read with an allocator omit `~ delete _`).
`[XmlObject]` structs with owned fields get a generated `XmlRelease()` method to free what a read
allocated.

## Streaming with `XmlReader`

`XmlReader` pulls events from memory (`XmlReader(text)`) or a `Stream` (`reader.Reset(stream)`)
without building a document tree. Event views (`Name`, `LocalName`, `Value`, `AttributeValue`) stay
valid until the next call to `Next()` or `Reset()`.

Given an Atom feed (`feed.xml`):

```xml
<feed xmlns="http://www.w3.org/2005/Atom">
  <entry>
    <title>Release 0.1.7</title>
    <link href="https://example.org/0.1.7"/>
  </entry>
</feed>
```

extract titles and links in a single streaming pass:

```beef
const String AtomNs = "http://www.w3.org/2005/Atom";

let reader = scope XmlReader(feedXml);
bool inTitle = false;
bool done = false;
while (!done)
{
	switch (Try!(reader.Next()))
	{
	case .StartElement:
		if (reader.NamespaceUri == AtomNs && reader.LocalName == "title")
			inTitle = true;
		else if (reader.NamespaceUri == AtomNs && reader.LocalName == "link" && reader.TryGetAttribute("href", let href))
			Console.WriteLine($"link: {href}");
	case .Text, .CData:
		if (inTitle)
			Console.WriteLine($"title: {reader.Value}");
	case .EndElement:
		if (reader.LocalName == "title")
			inTitle = false;
	case .EndOfDocument:
		done = true;
	default:
	}
}
```

## Untrusted input and DTD limits

XmlBeef never opens external DTDs or external entities, parses element nesting iteratively (no
recursion stack), and enables bounded entity expansion and size caps by default. Adjust limits on
`XmlReadConfig` (for example `DtdMode = .Prohibit` to forbid `<!DOCTYPE>` completely), or start from
`XmlReadConfig.Huge` for large trusted documents:

```beef
var config = XmlReadConfig();
config.DtdMode = .Prohibit;
config.MaxInputBytes = 4 * 1024 * 1024;
Try!(doc.Read(untrustedXml, config));               // XmlErrorKind.DtdProhibited or ResourceLimitExceeded
```

| Setting | Default | `Huge` | Applies to |
|---|---:|---:|---|
| `MaxDepth` | 256 | 2,048 | Nested elements |
| `MaxInputBytes` | none | none | Whole input size before transcoding |
| `MaxNodes` | none | none | Total elements in an `XmlDocument` |
| `MaxAttributesPerElement` | 4,096 | none | Attributes on one element (defaulted included) |
| `MaxNameBytes` | 50,000 | 10,000,000 | Element, attribute, entity, or PI target name |
| `MaxTextBytes` | 10,000,000 | 1,000,000,000 | Single decoded text, CDATA, comment, PI, or attribute value |
| `MaxNamespaceBindings` | 1,024 | none | Namespace declarations in scope at once |
| `MaxEntityDepth` | 20 | 40 | Nested entity expansion depth |
| `MaxEntityExpansionBytes` | 10,000,000 | 1,000,000,000 | Total bytes produced by entity expansion |
| `EntityAmplificationThreshold` | 1 MiB | 1 MiB | Expanded bytes before the amplification ratio applies |
| `MaxEntityAmplification` | 10× | 10× | Max expansion ratio past threshold (billion-laughs guard) |
| `MaxTokenBytes` | 10,000,000 | 1,000,000,000 | Bytes buffered for one construct on a `Stream` |

For numeric limits, `0` means unlimited.

## Performance

Measured on an AMD Ryzen 9 5900X (Linux x86-64, single thread) against 24 other XML implementations
across 8 inputs (~99 MB total: 17,387 SVG icons, Inkscape artwork, DTD-entity SVG exports, XMark-like
records, XHTML book in UTF-8 and UTF-16, OpenStreetMap, and namespace-heavy Atom), with every
implementation checked against libxml2's element/attribute/text checksums:

- **Document (`XmlDocument`):** 379–1,654 MB/s — **1.65–2.7× as fast as `roxmltree`** and
  3–7.5× as fast as `libxml2`, passing every input while checking full well-formedness, namespaces,
  and internal DTD subsets.
- **Streaming (`XmlReader`):** 463–1,840 MB/s — **1.4–2.7× as fast as `quick-xml`** and the fastest
  reader on every input in the comparison.
- **Typed (`[XmlObject]` on 15 MB `osm.xml`):**

| Implementation | `osm.xml` (MB/s) |
|---|---:|
| **XmlBeef (`[XmlObject]`)** | **139.7** |
| `quick-xml` + `serde` (Rust) | 90.4 |
| `XmlSerializer` (.NET) | 69.0 |
| `encoding/xml` `Unmarshal` (Go) | 23.2 |

<p align="center"><img src="docs/benchmark.svg" alt="XML parsing throughput of XmlBeef compared with 24 other XML implementations" width="820"></p>

<details>
<summary>Full benchmark table (MB/s for every implementation on every input)</summary>

<p align="center"><img src="docs/benchmark-table.svg" alt="Full XML benchmark results table across all implementations and inputs" width="880"></p>

</details>

[`bench/compare/results.md`](bench/compare/results.md) and
[`bench/compare/typed-results.md`](bench/compare/typed-results.md) have every table and harness
note. To reproduce, from `bench/compare/`:

```bash
./fetch.sh && ./build.sh && ./gen-inputs.py
./run.sh > results.md && ./plot.py
./run-typed.sh > typed-results.md
ONLY='XmlBeef.*' ./run.sh && ./plot.py        # later: remeasure only XmlBeef's columns, redraw
```

## Building and testing

```bash
beefbuild                                     # library and XmlTester CLI
beefbuild -test                               # unit tests (Debug)
beefbuild -test -config=TestRelease           # unit tests (Release)
bash ./test-codegen.sh                        # [XmlObject] compile-time diagnostics
bash ./test-leaks.sh                          # LeakSanitizer over unit tests

bash tests/fetch-suites.sh                    # fetch pinned W3C XML + SVG suites, then:
bash ./test-xml-conformance.sh                # W3C XML 1.0 + Namespaces suite (7 modes)
bash ./test-svg-corpus.sh                     # 2,390 W3C SVG 1.1 + resvg corpus SVGs
bash ./test-roundtrip.sh                      # PreserveStyle byte-exact round trips + random edits
bash ./test-collect.sh                        # CollectErrors fuzzing (memory vs. 16-byte stream)
```

`XmlTester` can also inspect, canonicalize, and format XML files directly:

```bash
./build/Debug_Linux64/XmlTester/XmlTester -write -indent 2 icon.svg
./build/Debug_Linux64/XmlTester/XmlTester -collect broken.xml
./build/Debug_Linux64/XmlTester/XmlTester -roundtrip out.svg icon.svg
```

## Documentation

Design, specification notes, and test-suite references are in `docs/`:

- [`docs/architecture.md`](docs/architecture.md) — how the reader, document, writers, and `[XmlObject]` work
- [`docs/status.md`](docs/status.md) — verification baseline, feature status, and open items
- [`docs/spec-reference.md`](docs/spec-reference.md) — XML 1.0 and Namespaces rules and edge cases
- [`docs/test-suites.md`](docs/test-suites.md) — the W3C conformance suite and SVG corpora
- [`docs/implementation-survey.md`](docs/implementation-survey.md) — existing implementations in Beef and
  eight other languages
- [`bench/compare/`](bench/compare/) — benchmarks against 24 other implementations

## License

MIT (see `LICENSE`).
