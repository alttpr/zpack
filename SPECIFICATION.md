# ZPack file specification

## 1 Introduction

The ZPack file format provides a means of sharing and providing one or more modifications to an arbitrary game file in a manner that focuses on extensibility, ease of access, dynamic inclusion, and developer enforcement.

### 1.1 Purpose

Existing formats provide either full change contracts or hyper-specific targets. ZPack aims to provide arbitrary, optional contracts grouped in a single container. ZPack does not seek to replace patch files for standalone projects; it intends to serve the niche of individual customization for projects such as randomizers.

ZPack is designed with the following goals:

- **Developer oversight** &ndash; All control is explicitly given to developers, allowing changes to be validated and rejected individually.
- **User accessibility** &ndash; Manifests are declarative trees with human-readable names to decrease the technical knowledge required to create packages.
- **Developer accessibility** &ndash; ZPack builds on established formats with existing libraries in many modern programming languages.
- **Simple consumption** &ndash; ZPacks are single-file packages. ZPacks are easy to share and upload; user interfaces are simplified.
- **Future proofed** &ndash; Declarative names remain valid across game versions; only applications that apply packages require an update.
- **Extensibility** &ndash; ZPack is designed so that other communities may adopt it as a format and extend the manifest with domain-specific annotations.

## 1.2 Terminology and definitions

### 1.2.1 ZPack definitions

<dl>

<dt>asset</dt>
<dd>The content or file to be inserted.</dd>

<dt>consumer</dt>
<dd>An application that reads and/or applies ZPack files.</dd>

<dt>implementer</dt>
<dd>An application that generates ZPack files.</dd>

<dt>package</dt>
<dd>A <code>.zpack</code> file conforming to this specification.</dd>

<dt>payload</dt>
<dd>A declaration of an asset.</dd>

<dt>user</dt>
<dd>An individual creating or applying packages via application.</dd>

</dl>

### 1.2.2 XML terminology

This specification uses the following XML terminology as per the [XML 1.0 Specification](https://www.w3.org/TR/xml/) and [Document Object Model (DOM) Level 3 Core Specification](https://www.w3.org/TR/DOM-Level-3-Core/glossary.html):

***XML***\
***attribute***\
***child***\
***children***\
***content***\
***descendant***\
***element***\
***name***\
***namespace URI***\
***namespace prefix***\
***parent***\
***root node***\
***schema***\
***sibling***\
***token***

## 2 Implementation

Packages shall be bundled as a ZIP archive and assigned the `.zpack` file extension. The structure of the archive shall be:

```
FILE.zpack
├── manifest.xml
└── assets/
   ├── [user defined]
   └── ...
```

### 2.1 Security

Implementers shall be responsible for protecting users against known ZIP and XML attack vectors.

The following recommendations are made:

- Explicitly prohibit DTD processing and throw an exception if any definitions occur.
- Reject all archive entries that do not match their header size exactly.
- Set an extraction limit appropriate for the project. Choose a size around one order of magnitude larger than the average game file.

## 3 Manifest files

The manifest shall be a well-formed XML file named `manifest.xml` at the root of the archive. XML is chosen over other serialization formats for its expressive semantics and mature schema validation. A package must contain a manifest.

The root element of a manifest file shall be a `zpack` element in the `https://alttpr.com/zpack` namespace (`xmlns="https://alttpr.com/zpack"`). The root must contain the `version` attribute. The `zpack` node may reference a published ZPack schema for said version.

The `zpack` element allows two elements as its children.

### 3.1 meta

The manifest's `zpack` element must include the `meta` element which provides information about the package itself.

The `meta` element must contain the following child elements:

* `name` &ndash; the name of the package.

The `meta` element may contain the following child elements:

* `author` &ndash; the author of the package
* `version` &ndash; the package version
* `game` &ndash; the target game, etc.
* `properties` &ndash; user-defined key-value pairs

> *Example:* The snippet below is a valid package metadata block.
>
> ```xml
> <meta>
>   <name>My Sprite</name>
>   <author>Suzu</author>
>   <version>3.1</version>
>   <game>Zelda 56</game>
>   <properties>
>     <Gender>Female</Gender>
>     <Age>11</Age>
>     <Cuteness>99</Cuteness>
>   </properties>
> </meta>
> ```
>
> *End example.*

#### 3.1.1 name

The `name` element shall contain a name for the package. This name should be concise and human-readable. The `name` element must be included. This element must not be empty nor consist only of white space.

#### 3.1.2 author

The `author` element shall declare the individual(s) who compiled and/or created the package irrespective of the authorship of the payloads within. If a package contains multiple authors, their names should be comma-separated.

The `author` element may be omitted.

#### 3.1.3 version

The `version` element shall contain a valid versioning string of between 1 and 4 (inclusive) numeric strings separated by dots with an optional `v` or `V` prefix, optional `-` alphanumeric suffix, and/or optional `+` alphanumeric suffix.

The `version` element may be omitted.

> *Example:* The strings below are valid versioning strings.
>
> - `1`
> - `1-yes`
> - `v1.0`
> - `v1.2.3.4`
> - `10.200.3000-alpha+wednesday`
> - `V09.08.13.001-a-1.b-2.c-3+a.b.c`
>
> *End example.*

#### 3.1.4 game

The `game` element shall describe the target game or project the package is intended for.

The `game` element may be omitted.

#### 3.1.5 properties

The `properties` element may contain any number of arbitrary, user-defined key-value pairs as child elements. Children of the `properties` element must only contain simple content and no child elements themselves. This shall be enforced by implementers of the specification, as it cannot be enforced with schema alone.

The `properties` element may be omitted.

### 3.2 Package contents

The `contents` element may contain any number of payload, selection, group, and/or group selection elements.

The `contents` element may be omitted. An omitted `contents` element shall be understood as representing no change. The metadata of such a package shall express what this lack of change embodies.

Payloads shall be treated as individual requests to a consumer. Consumers may reject, amend, reformat, or repurpose any payload contained in the package.

### 3.3 Payload elements

A **payload element** is any element that directly declares a payload.

Valid payload elements:

- `file`
- `hex`
- `text`

#### 3.3.1 file

The content of a `file` element shall be a path relative to the `assets/` folder of the archive and read as binary data. The content of a `file` element must not be empty.

> `<file>[path]</file>`

A path that resolves to a location outside of the `assets/` folder shall be considered invalid and must be rejected. Only forward slashes (`/`) shall be used as path separators.

All paths referenced by file payloads must exist in the `assets/` folder.

The following characters must be rejected from file paths:

- Illegal path characters: `<` `>` `:` `"` `|` `?` `*`
- Windows-only path separator: `\`
- Unicode `General_Category=Other`: `\t` `\n` *etc.*

File paths must be rejected if they do not meet all the following criteria:

- Spaces must not appear immediately before or after a separator.
- Paths must not use relative navigation such as `.` and `..`.

> *Example:* The snippet below declares a file payload that is located at `assets/sprite.bin` in the archive.
>
> `<file>sprite.bin</file>`
>
> *End example.*

#### 3.3.2 hex

The content of a `hex` element shall be ASCII-encoded bytes without spaces. The number of hexadecimal digits shall be even. The content of a `hex` element must not be empty.

`<hex>[values]</hex>`

Bytes should be listed in the order that they will be inserted into the target game's binary.

Hex elements should not be used for payloads larger than 64 bytes.

> *Example:* The snippet below declares a payload of 4 bytes: [0xAB, 0xCD, 0x01, 0x23].
>
> `<hex>ABCD0123</hex>`
>
> *End example.*

#### 3.3.3 text

The content of a `text` element shall be text data for the consumer to parse. The content of a `text` element may be empty.

`<text>[text]</text>`

> *Example:* The snippet below declares a textual payload of "i love monkeys".
>
> `<text>i love monkeys</text>`
>
> *End example.*

### 3.4 Payload metadata

Payload elements may include descriptive metadata attributes:

* `name` &ndash; the name of the payload. This name should be concise and human-readable.
* `author` &ndash; the original author of the payload

> *Example:* The `text` element below contains metadata that provides a name for the payload and its author.
>
> `<text name="Loud" author="Sally">EXAMPLE</text>`
>
> *End example.*

### 3.5 Payload selections

A **payload selection** is declared with a `choice` element, which must include the `target` attribute and at least one child payload element. The consumer may select one or more elements from the collection by any means.

The children of a `choice` element must not include the `target` attribute.

A `choice` element must only include payload elements.

Payload selections may contain a `name` attribute to describe its options. This name should be concise and human-readable.

> *Example:* The `choice` element below contains three options.
>
> ```xml
> <choice name="Cool" target="example">
>   <text name="Placeholder">Lorem ipsum</text>
>   <text>Lorem ip s'more</text>
>   <text name="Bob" author="Frank">Bob</text>
> </choice>
> ```
>
> *End example.*

### 3.6 Groups

Items may be grouped together using a `group` element.

The targets of children in a group element must be unique against the following:

- Payloads and payload selections that are siblings of the parent group
- Siblings of the same parent group
- Children of sibling groups when the group is not the child of a `groupChoice`

Groups may contain a `name` attribute to describe the elements it contains. This name should be concise and human-readable.

Groups must only contain payload elements and/or `choice` elements as children.

### 3.7 Group selections

Groups may be collected into a **group selection** declared with a `groupChoice` element.

Groups selections must only contain `group` elements as children.

Group selections may contain a `name` attribute to describe its options. This name should be concise and human-readable.

The targets within a selectable group must be unique amongst said group's members, as well as payloads, choices, and descendants of groups at the same level as the enclosing group selection element.

In the following cases, target uniqueness cannot be enforced during manifest validation:

* Children of groups of a single group selection
* Children of groups of different group selections

In such cases, the consumer shall be responsible for collision resolution, as target uniqueness cannot be validated until all selections are made.

> *Example:* The snippet below is valid in the schema as conflicts cannot occur until the consumer has made a selection.
>
> ```
> <groupChoice>
>   <group>
>     <text target="A">...</text>
>     <text target="B">...</text>
>   </group>
>
>   <group>
>     <text target="A">...</text>
>   </group>
>
>   <group>
>     <text target="B">...</text>
>   </group>
> </groupChoice>
>
> <groupChoice>
>   <group>
>     <text target="B">...</text>
>   </group>
>
>   <group>
>     <text target="C">...</text>
>   </group>
> </groupChoice>
> ```
>
> *End example.*

### 3.8 Targeting

The target attribute of an item shall be standardized to the NCName XML Schema data type:

* Must begin with a letter or underscore (`_`)
* Must only include letters, numbers, underscores, hyphens, periods, and modifiers

Target attributes must be unique among children of the `contents` element.

The ZPack specification does not define valid target values and leaves derived formats to individual projects.

An absolute payload is a payload element that is a child of a `contents` or `group` element. Absolute payload elements must include the `target` attribute.

## 4 Assets

All file assets must be located in the `assets/` folder. Packages that contain no file assets may omit the `assets/` folder.

The `assets/` folder should not include files that are not referenced in the manifest.

File assets shall be stored as binary data irrespective of their intended format. File assets containing text should use UTF-8 encoding and omit the BOM (byte order mark).

## 5 Extensions

The descendants of the `contents` element may be extended with custom extension attributes. Extension attributes must be scoped explicitly to a namespace. No-namespace attributes shall be considered reserved.

The namespace name `https://alttpr.com/zpack` and prefix 'zpack' shall be reserved. The URI shall not be interpreted as an indication of target game or project. `alttpr` is chosen as the organization that designed the format.

> *Example:* The tag below declares a custom namespace and prefix.
>
> `<zpack version="1.0" xmlns="https://alttpr.com/zpack" xmlns:mygame="urn:zpack/mygame">`
>
> *End example.*

Tool-makers and communities shall be responsible for defining and adjudicating extension namespaces and attributes contained therein. Guidelines on creating and specifying an extension are provided in [EXTENSIONS.md](EXTENSIONS.md).

Extensions to attributes shall be allowed only via creation of an ancilliary schema. Extensions must not fork or copy then modify the base ZPack schema. Doing so shall be considered a separate format and must be considered non-compliant with this specification.
