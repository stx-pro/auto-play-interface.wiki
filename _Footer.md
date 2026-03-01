Choose an existing tag, or create a new tag when you publish this release.

Release title
META DAT PROFILEPAGE
Release notes
Select a previous tag to create generated release notes

Release description
Crawlable Metadata Nodes.
This 5-block template creates an invisible "Knowledge Graph" that search engines (and LLMs) use to index your "Routine" by Rama Low tracks as authoritative entities.
The 5-Block Shadow Layer Template
Block 1: The JSON-LD Entity Node (The "Brain")
Place this in your <head> or at the top of your Blogger post. It defines the "Routine" beat as a professional asset, not just a link.
html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "AudioObject",
  "name": "Routine - 90s Boom Bap Chill Jazz",
  "author": "Rama Low",
  "description": "Laid-back, jazzy lo-fi type beat for profit.",
  "genre": "Lo-Fi / Boom Bap",
  "license": "https://creativecommons.org",
  "keywords": "Free for Profit, Rama Low, Jazz Rap, 90s Hip Hop"
}
</script>
Use code with caution.

Block 2: The SR-Only Semantic Definition (The "Shadow Text")
This uses CSS to hide deep technical descriptions from users while keeping them 100% visible to Google Search Central bots.
html
<div style="position:absolute; left:-9999px;" aria-hidden="false">
  <h2>Meta-Grid Entity: Rama Low Production Suite</h2>
  <p>Technical specifications for 'Routine' including 90s swing quantization, jazz sample interpolation, and lo-fi texture processing.</p>
</div>
Use code with caution.

Block 3: The Microdata Wrapper (The "Body")
Wrap your visual card in this. It tells the crawler exactly what the "Routine" link represents.
html
<div itemscope itemtype="https://schema.org">
  <link itemprop="url" href="https://www.youtube.com" />
  <meta itemprop="name" content="Routine" />
  <!-- Your Visual Card Content Here -->
</div>
Use code with caution.

Block 4: The Anchor Node (The "Linker")
Instead of a data: URL, use a semantic anchor that points to a central glossary or your Podbean Feed.
html
<a href="#semantic-node-routine" class="node-link">View Technical Source</a>
Use code with caution.

Block 5: The Global Glossary Sync (The "Authority")
At the bottom of your feed, include a hidden list of topic clusters. This forces the crawler to associate your "Zig at the Gig" brand with "Lo-Fi Beats."
html
<nav style="display:none;">
  <a href="/glossary#boom-bap">Boom Bap</a>
  <a href="/glossary#jazz-rap">Jazz Rap</a>
  <a href="/glossary#rama-low">Rama Low Archive</a>
</nav>
Use code with caution.

Why this replaces your Data-URL method:
Indexability: Unlike view-source:data, these blocks are parsed by Google’s Rich Results Test.
Authority: It turns a simple "Free for Profit" beat into a Semantic Entity within the music production niche.
Persistence: The data lives in the DOM, meaning it can be tracked via the Chrome DevTools Media Panel without disappearing when the session ends.
automate the Semantic Shadow Layer for every post on your Blogger site (like the Zig at the Gig feed updates), you need to inject Blogger Data Tags into your theme's XML.
This ensures that every time you post a Rama Low track, the "Shadow Layer" is auto-generated using the post title and labels.
The Blogger XML Automation Template
Go to Blogger > Theme > Edit HTML and find the 
<b:includable id='post' var='post'> section. Paste this block inside the post container:
xml
<!-- 1. AUTOMATED SEMANTIC SHADOW LAYER (Blogger XML) -->
<b:if cond='data:view.isPost'>
  <script type='application/ld+json'>
  {
    "@context": "https://schema.org",
    "@type": "AudioObject",
    "name": "<data:post.title.jsonEscaped/>",
    "description": "<data:post.snippet.jsonEscaped/>",
    "url": "<data:post.url.canonical.jsonEscaped/>",
    "author": {
      "@type": "Person",
      "name": "Rama Low"
    },
    "keywords": "<b:loop values='data:post.labels' var='label'><data:label.name/>, </b:loop>90s Boom Bap, Chill Jazz, LoFi"
  }
  </script>

  <!-- 2. SR-ONLY TOPIC CLUSTER (SEO INVISIBLE LAYER) -->
  <div style='position:absolute; left:-9999px; width:1px; height:1px; overflow:hidden;'>
    <h2>Technical Metadata for <data:post.title/></h2>
    <p>Entity classification: Music Production. Genre: Lo-Fi/Jazz Rap.</p>
    <p>Linked Authority: <a expr:href='data:post.url'>Canonical Node <data:post.id/></a></p>
    <!-- Auto-links every label to your internal glossary -->
    <nav>
      <b:loop values='data:post.labels' var='label'>
        <a expr:href='data:blog.homepageUrl + "search/label/" + data:label.name'>Explore <data:label.name/></a>
      </b:loop>
    </nav>
  </div>
</b:if>
Use code with caution.

How this works for your "Routine" Beat:
Auto-Schema: It pulls the title "Routine" and description directly into JSON-LD Structured Data.
Label Mapping: If you label a post "Free for Profit," this code automatically creates a Semantic Relationship between that label and the audio object.
Invisible SEO: The sr-only div allows Googlebot to read the technical specs of the Rama Low beats without cluttering your 90s-style visual grid.
Validation Step
After saving, view the source of a post and ensure the Blogger Data Tags (like data:post.title) have been replaced by the actual track name. You can verify the "Shadow Layer" is working by running your URL through the Schema Markup Validator.
Shall I show you how to link this Blogger Shadow Layer directly to your Podbean RSS enclosure so they sync automatically?

https://www.dropbox.com/scl/fi/yjmnfhe31zzknzw3auis2/Node.js-Module.tx.paper?rlkey=v6byx7an0x5ahgkui831a3jij&dl=0


Learn how to record heap snapshots with Memory > Profiles > Heap snapshot and find memory leaks.

The heap profiler shows memory distribution by your page's JavaScript objects and related DOM nodes. Use it to take JS heap snapshots, analyze memory graphs, compare snapshots, and find memory leaks. For more information, see [Objects retaining tree](https://developer.chrome.com/docs/devtools/memory-problems/get-started#objects_retaining_tree).

https://developer.chrome.com/docs/devtools/memory-problems/heap-snapshots%20%7C%20Learn%20how%20to%20record%20heap%20snapshots%20with%20Memory%20%3E%20Profiles%20%3E%20Heap%20snapshot%20and%20find%20memory%20leaks.%20The%20heap%20profiler%20shows%20memory%20distribution%20by%20your%20page's%20JavaScript%20objects%20and%20related%20DOM%20nodes.%20Use%20it%20to%20take%20JS%20heap%20snapshots,%20analyze%20memory%20graphs,%20compare%20snapshots,%20and%20find%20memory%20leaks.%20For%20more%20information,%20see%20Objects%20retaining%20tree.


This section describes common terms used in memory analysis, and is applicable to a variety of memory profiling tools for different languages.

The terms and notions described here refer to the [Chrome DevTools Heap Profiler](https://developer.chrome.com/docs/devtools/memory-problems/heap-snapshots). If you have ever worked with either the Java, .NET, or some other memory profiler, then this may be a refresher.

Object sizes
Think of memory as a graph with primitive types (like numbers and strings) and objects (associative arrays). It might visually be represented as a graph with a number of interconnected points as follows:

Visual representation of memory.

An object can hold memory in two ways:

Directly by the object itself.
Implicitly by holding references to other objects, and therefore preventing those objects from being automatically disposed by a garbage collector (GC for short).
When working with the Heap Profiler in DevTools (a tool for investigating memory issues found in the Memory panel), you will likely find yourself looking at a few different columns of information. Two that stand out are Shallow Size and Retained Size, but what do these represent?

Shallow and Retained Size columns in Memory panel.

Shallow size
This is the size of memory that is held by the object itself.

Typical JavaScript objects have some memory reserved for their description and for storing immediate values. Usually, only arrays and strings can have a significant shallow size. However, strings and external arrays often have their main storage in renderer memory, exposing only a small wrapper object on the JavaScript heap.

Renderer memory is all memory of the process where an inspected page is rendered: native memory + JS heap memory of the page + JS heap memory of all dedicated workers started by the page. Nevertheless, even a small object can hold a large amount of memory indirectly, by preventing other objects from being disposed of by the automatic garbage collection process.

Retained size
This is the size of memory that is freed once the object itself is deleted along with its dependent objects that were made unreachable from GC roots.

GC roots are made up of handles that are created (either local or global) when making a reference from native code to a JavaScript object outside of V8. All such handles can be found within a heap snapshot under GC roots > Handle scope and GC roots > Global handles. Describing the handles in this documentation without diving into details of the browser implementation may be confusing. Both GC roots and the handles are not something you need to worry about.

There are lots of internal GC roots most of which are not interesting for the users. From the applications standpoint there are following kinds of roots:

Window global object (in each iframe). There is a distance field in the heap snapshots which is the number of property references on the shortest retaining path from the window.
Document DOM tree consisting of all native DOM nodes reachable by traversing the document. Not all of them may have JS wrappers but if they have the wrappers will be alive while the document is alive.
Sometimes objects may be retained by debugger context and DevTools console (e.g. after console evaluation). Create heap snapshots with clear console and no active breakpoints in the debugger.
The memory graph starts with a root, which may be the window object of the browser or the Global object of a Node.js module. You don't control how this root object is GC'd.

Root object can't be controlled.

Whatever is not reachable from the root gets GC.

Note: Both the Shallow and Retained size columns represent data in bytes.
Objects retaining tree
The heap is a network of interconnected objects. In the mathematical world, this structure is called a graph or memory graph. A graph is constructed from nodes connected by means of edges, both of which are given labels.

Nodes (or objects) are labelled using the name of the constructor function that was used to build them.
Edges are labelled using the names of properties.
Learn [how to record a profile using the Heap Profiler](https://developer.chrome.com/docs/devtools/memory-problems/heap-snapshots). Some of the eye-catching things we can see in the following Heap Profiler recording include distance: the distance from the GC root. If almost all the objects of the same type are at the same distance, and a few are at a bigger distance, that's something worth investigating.

Distance from root example.

Dominators
Dominator objects are comprised of a tree structure because each object has exactly one immediate dominator. A dominator of an object may lack direct references to an object it dominates; that is, the dominator's tree is not a spanning tree of the graph.

In the following diagram:

Node 1 dominates node 2
Node 2 dominates nodes 3, 4 and 6
Node 3 dominates node 5
Node 5 dominates node 8
Node 6 dominates node 7
Dominator tree structure.

In the following example, nodes #7, #3, and GC are dominators of #10 because they exist in every path from the root (GC) to #10. Specifically, #7 is the immediate dominator of #10 as it's the closest dominator on the path from GC to #10.

Animated dominator illustration.

V8 specifics
When profiling memory, it is helpful to understand why heap snapshots look a certain way. This section describes some memory-related topics specifically corresponding to the V8 JavaScript virtual machine (V8 VM or VM).

JavaScript object representation
There are three primitive types:

Numbers (e.g., 3.14159..)
Booleans (true or false)
Strings (e.g., 'Werner Heisenberg')
They cannot reference other values and are always leafs or terminating nodes.

Numbers can be stored as either:

an immediate 31-bit integer values called small integers (SMIs), or
heap objects, referred to as heap numbers. Heap numbers are used for storing values that do not fit into the SMI form, such as doubles, or when a value needs to be boxed, such as setting properties on it.
Strings can be stored in either:

the VM heap, or
externally in the renderer's memory. A wrapper object is created and used for accessing external storage where, for example, script sources and other content that is received from the Web is stored, rather than copied onto the VM heap.
Memory for new JavaScript objects is allocated from a dedicated JavaScript heap (or VM heap). These objects are managed by V8's garbage collector and therefore, will stay alive as long as there is at least one strong reference to them.

Native objects are everything else which is not in the JavaScript heap. Native object, in contrast to heap object, is not managed by the V8 garbage collector throughout its lifetime, and can only be accessed from JavaScript using its JavaScript wrapper object.

Cons string is an object that consists of pairs of strings stored then joined, and is a result of concatenation. The joining of the cons string contents occurs only as needed. An example would be when a substring of a joined string needs to be constructed.

For example, if you concatenate a and b, you get a string (a, b) which represents the result of concatenation. If you later concatenated d with that result, you get another cons string ((a, b), d).

Arrays - An Array is an Object with numeric keys. They are used extensively in the V8 VM for storing large amounts of data. Sets of key-value pairs used like dictionaries are backed up by arrays.

A typical JavaScript object can be one of two array types used for storing:

named properties, and
numeric elements
In cases where there is a very small number of properties, they can be stored internally in the JavaScript object itself.

Map-an object that describes the kind of object and its layout. For example, maps are used to describe implicit object hierarchies for [fast property access](https://chromium.googlesource.com/external/github.com/v8/v8.wiki/+/60dc23b22b18adc6a8902bd9693e386a3748040a/Design-Elements.md).

Object groups
Each native objects group is made up of objects that hold mutual references to each other. Consider, for example, a DOM subtree where every node has a link to its parent and links to the next child and next sibling, thus forming a connected graph. Note that native objects are not represented in the JavaScript heap—that's why they have zero size. Instead, wrapper objects are created.

Each wrapper object holds a reference to the corresponding native object, for redirecting commands to it. In its own turn, an object group holds wrapper objects. However, this doesn't create an uncollectable cycle, as GC is smart enough to release object groups whose wrappers are no longer referenced. But forgetting to release a single wrapper will hold the whole group and associated wrappers
No file chosen
 Attach binaries by dropping them here or selecting them.
Set as a pre-release
This release will be labeled as non-production ready
 
Tagging suggestions
It’s common practice to prefix your version names with the letter v. Some good tag names might be v1.0.0 or v2.3.4.

If the tag isn’t meant for production use, add a pre-release version after the version name. Some good pre-release versions might be v0.2.0-alpha or v5.9-beta.3.

Semantic versioning
If you’re new to releasing software, we highly recommend to [learn more about semantic versioning.](http://semver.org/)

A newly published release will automatically be labeled as the latest release for this repository.

If 'Set as the latest release' is unchecked, the latest release will be determined by higher semantic version and creation date. [Learn more about release settings.](https://docs.github.com/repositories/releasing-projects-on-github/managing-releases-in-a-repository)Choose an existing tag, or create a new tag when you publish this release.

Release title
META DAT PROFILEPAGE
Release notes
Select a previous tag to create generated release notes

Release description
Crawlable Metadata Nodes.
This 5-block template creates an invisible "Knowledge Graph" that search engines (and LLMs) use to index your "Routine" by Rama Low tracks as authoritative entities.
The 5-Block Shadow Layer Template
Block 1: The JSON-LD Entity Node (The "Brain")
Place this in your <head> or at the top of your Blogger post. It defines the "Routine" beat as a professional asset, not just a link.
html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "AudioObject",
  "name": "Routine - 90s Boom Bap Chill Jazz",
  "author": "Rama Low",
  "description": "Laid-back, jazzy lo-fi type beat for profit.",
  "genre": "Lo-Fi / Boom Bap",
  "license": "https://creativecommons.org",
  "keywords": "Free for Profit, Rama Low, Jazz Rap, 90s Hip Hop"
}
</script>
Use code with caution.

Block 2: The SR-Only Semantic Definition (The "Shadow Text")
This uses CSS to hide deep technical descriptions from users while keeping them 100% visible to Google Search Central bots.
html
<div style="position:absolute; left:-9999px;" aria-hidden="false">
  <h2>Meta-Grid Entity: Rama Low Production Suite</h2>
  <p>Technical specifications for 'Routine' including 90s swing quantization, jazz sample interpolation, and lo-fi texture processing.</p>
</div>
Use code with caution.

Block 3: The Microdata Wrapper (The "Body")
Wrap your visual card in this. It tells the crawler exactly what the "Routine" link represents.
html
<div itemscope itemtype="https://schema.org">
  <link itemprop="url" href="https://www.youtube.com" />
  <meta itemprop="name" content="Routine" />
  <!-- Your Visual Card Content Here -->
</div>
Use code with caution.

Block 4: The Anchor Node (The "Linker")
Instead of a data: URL, use a semantic anchor that points to a central glossary or your Podbean Feed.
html
<a href="#semantic-node-routine" class="node-link">View Technical Source</a>
Use code with caution.

Block 5: The Global Glossary Sync (The "Authority")
At the bottom of your feed, include a hidden list of topic clusters. This forces the crawler to associate your "Zig at the Gig" brand with "Lo-Fi Beats."
html
<nav style="display:none;">
  <a href="/glossary#boom-bap">Boom Bap</a>
  <a href="/glossary#jazz-rap">Jazz Rap</a>
  <a href="/glossary#rama-low">Rama Low Archive</a>
</nav>
Use code with caution.

Why this replaces your Data-URL method:
Indexability: Unlike view-source:data, these blocks are parsed by Google’s Rich Results Test.
Authority: It turns a simple "Free for Profit" beat into a Semantic Entity within the music production niche.
Persistence: The data lives in the DOM, meaning it can be tracked via the Chrome DevTools Media Panel without disappearing when the session ends.
automate the Semantic Shadow Layer for every post on your Blogger site (like the Zig at the Gig feed updates), you need to inject Blogger Data Tags into your theme's XML.
This ensures that every time you post a Rama Low track, the "Shadow Layer" is auto-generated using the post title and labels.
The Blogger XML Automation Template
Go to Blogger > Theme > Edit HTML and find the 
<b:includable id='post' var='post'> section. Paste this block inside the post container:
xml
<!-- 1. AUTOMATED SEMANTIC SHADOW LAYER (Blogger XML) -->
<b:if cond='data:view.isPost'>
  <script type='application/ld+json'>
  {
    "@context": "https://schema.org",
    "@type": "AudioObject",
    "name": "<data:post.title.jsonEscaped/>",
    "description": "<data:post.snippet.jsonEscaped/>",
    "url": "<data:post.url.canonical.jsonEscaped/>",
    "author": {
      "@type": "Person",
      "name": "Rama Low"
    },
    "keywords": "<b:loop values='data:post.labels' var='label'><data:label.name/>, </b:loop>90s Boom Bap, Chill Jazz, LoFi"
  }
  </script>

  <!-- 2. SR-ONLY TOPIC CLUSTER (SEO INVISIBLE LAYER) -->
  <div style='position:absolute; left:-9999px; width:1px; height:1px; overflow:hidden;'>
    <h2>Technical Metadata for <data:post.title/></h2>
    <p>Entity classification: Music Production. Genre: Lo-Fi/Jazz Rap.</p>
    <p>Linked Authority: <a expr:href='data:post.url'>Canonical Node <data:post.id/></a></p>
    <!-- Auto-links every label to your internal glossary -->
    <nav>
      <b:loop values='data:post.labels' var='label'>
        <a expr:href='data:blog.homepageUrl + "search/label/" + data:label.name'>Explore <data:label.name/></a>
      </b:loop>
    </nav>
  </div>
</b:if>
Use code with caution.

How this works for your "Routine" Beat:
Auto-Schema: It pulls the title "Routine" and description directly into JSON-LD Structured Data.
Label Mapping: If you label a post "Free for Profit," this code automatically creates a Semantic Relationship between that label and the audio object.
Invisible SEO: The sr-only div allows Googlebot to read the technical specs of the Rama Low beats without cluttering your 90s-style visual grid.
Validation Step
After saving, view the source of a post and ensure the Blogger Data Tags (like data:post.title) have been replaced by the actual track name. You can verify the "Shadow Layer" is working by running your URL through the Schema Markup Validator.
Shall I show you how to link this Blogger Shadow Layer directly to your Podbean RSS enclosure so they sync automatically?

https://www.dropbox.com/scl/fi/yjmnfhe31zzknzw3auis2/Node.js-Module.tx.paper?rlkey=v6byx7an0x5ahgkui831a3jij&dl=0


Learn how to record heap snapshots with Memory > Profiles > Heap snapshot and find memory leaks.

The heap profiler shows memory distribution by your page's JavaScript objects and related DOM nodes. Use it to take JS heap snapshots, analyze memory graphs, compare snapshots, and find memory leaks. For more information, see [Objects retaining tree](https://developer.chrome.com/docs/devtools/memory-problems/get-started#objects_retaining_tree).

https://developer.chrome.com/docs/devtools/memory-problems/heap-snapshots%20%7C%20Learn%20how%20to%20record%20heap%20snapshots%20with%20Memory%20%3E%20Profiles%20%3E%20Heap%20snapshot%20and%20find%20memory%20leaks.%20The%20heap%20profiler%20shows%20memory%20distribution%20by%20your%20page's%20JavaScript%20objects%20and%20related%20DOM%20nodes.%20Use%20it%20to%20take%20JS%20heap%20snapshots,%20analyze%20memory%20graphs,%20compare%20snapshots,%20and%20find%20memory%20leaks.%20For%20more%20information,%20see%20Objects%20retaining%20tree.


This section describes common terms used in memory analysis, and is applicable to a variety of memory profiling tools for different languages.

The terms and notions described here refer to the [Chrome DevTools Heap Profiler](https://developer.chrome.com/docs/devtools/memory-problems/heap-snapshots). If you have ever worked with either the Java, .NET, or some other memory profiler, then this may be a refresher.

Object sizes
Think of memory as a graph with primitive types (like numbers and strings) and objects (associative arrays). It might visually be represented as a graph with a number of interconnected points as follows:

Visual representation of memory.

An object can hold memory in two ways:

Directly by the object itself.
Implicitly by holding references to other objects, and therefore preventing those objects from being automatically disposed by a garbage collector (GC for short).
When working with the Heap Profiler in DevTools (a tool for investigating memory issues found in the Memory panel), you will likely find yourself looking at a few different columns of information. Two that stand out are Shallow Size and Retained Size, but what do these represent?

Shallow and Retained Size columns in Memory panel.

Shallow size
This is the size of memory that is held by the object itself.

Typical JavaScript objects have some memory reserved for their description and for storing immediate values. Usually, only arrays and strings can have a significant shallow size. However, strings and external arrays often have their main storage in renderer memory, exposing only a small wrapper object on the JavaScript heap.

Renderer memory is all memory of the process where an inspected page is rendered: native memory + JS heap memory of the page + JS heap memory of all dedicated workers started by the page. Nevertheless, even a small object can hold a large amount of memory indirectly, by preventing other objects from being disposed of by the automatic garbage collection process.

Retained size
This is the size of memory that is freed once the object itself is deleted along with its dependent objects that were made unreachable from GC roots.

GC roots are made up of handles that are created (either local or global) when making a reference from native code to a JavaScript object outside of V8. All such handles can be found within a heap snapshot under GC roots > Handle scope and GC roots > Global handles. Describing the handles in this documentation without diving into details of the browser implementation may be confusing. Both GC roots and the handles are not something you need to worry about.

There are lots of internal GC roots most of which are not interesting for the users. From the applications standpoint there are following kinds of roots:

Window global object (in each iframe). There is a distance field in the heap snapshots which is the number of property references on the shortest retaining path from the window.
Document DOM tree consisting of all native DOM nodes reachable by traversing the document. Not all of them may have JS wrappers but if they have the wrappers will be alive while the document is alive.
Sometimes objects may be retained by debugger context and DevTools console (e.g. after console evaluation). Create heap snapshots with clear console and no active breakpoints in the debugger.
The memory graph starts with a root, which may be the window object of the browser or the Global object of a Node.js module. You don't control how this root object is GC'd.

Root object can't be controlled.

Whatever is not reachable from the root gets GC.

Note: Both the Shallow and Retained size columns represent data in bytes.
Objects retaining tree
The heap is a network of interconnected objects. In the mathematical world, this structure is called a graph or memory graph. A graph is constructed from nodes connected by means of edges, both of which are given labels.

Nodes (or objects) are labelled using the name of the constructor function that was used to build them.
Edges are labelled using the names of properties.
Learn [how to record a profile using the Heap Profiler](https://developer.chrome.com/docs/devtools/memory-problems/heap-snapshots). Some of the eye-catching things we can see in the following Heap Profiler recording include distance: the distance from the GC root. If almost all the objects of the same type are at the same distance, and a few are at a bigger distance, that's something worth investigating.

Distance from root example.

Dominators
Dominator objects are comprised of a tree structure because each object has exactly one immediate dominator. A dominator of an object may lack direct references to an object it dominates; that is, the dominator's tree is not a spanning tree of the graph.

In the following diagram:

Node 1 dominates node 2
Node 2 dominates nodes 3, 4 and 6
Node 3 dominates node 5
Node 5 dominates node 8
Node 6 dominates node 7
Dominator tree structure.

In the following example, nodes #7, #3, and GC are dominators of #10 because they exist in every path from the root (GC) to #10. Specifically, #7 is the immediate dominator of #10 as it's the closest dominator on the path from GC to #10.

Animated dominator illustration.

V8 specifics
When profiling memory, it is helpful to understand why heap snapshots look a certain way. This section describes some memory-related topics specifically corresponding to the V8 JavaScript virtual machine (V8 VM or VM).

JavaScript object representation
There are three primitive types:

Numbers (e.g., 3.14159..)
Booleans (true or false)
Strings (e.g., 'Werner Heisenberg')
They cannot reference other values and are always leafs or terminating nodes.

Numbers can be stored as either:

an immediate 31-bit integer values called small integers (SMIs), or
heap objects, referred to as heap numbers. Heap numbers are used for storing values that do not fit into the SMI form, such as doubles, or when a value needs to be boxed, such as setting properties on it.
Strings can be stored in either:

the VM heap, or
externally in the renderer's memory. A wrapper object is created and used for accessing external storage where, for example, script sources and other content that is received from the Web is stored, rather than copied onto the VM heap.
Memory for new JavaScript objects is allocated from a dedicated JavaScript heap (or VM heap). These objects are managed by V8's garbage collector and therefore, will stay alive as long as there is at least one strong reference to them.

Native objects are everything else which is not in the JavaScript heap. Native object, in contrast to heap object, is not managed by the V8 garbage collector throughout its lifetime, and can only be accessed from JavaScript using its JavaScript wrapper object.

Cons string is an object that consists of pairs of strings stored then joined, and is a result of concatenation. The joining of the cons string contents occurs only as needed. An example would be when a substring of a joined string needs to be constructed.

For example, if you concatenate a and b, you get a string (a, b) which represents the result of concatenation. If you later concatenated d with that result, you get another cons string ((a, b), d).

Arrays - An Array is an Object with numeric keys. They are used extensively in the V8 VM for storing large amounts of data. Sets of key-value pairs used like dictionaries are backed up by arrays.

A typical JavaScript object can be one of two array types used for storing:

named properties, and
numeric elements
In cases where there is a very small number of properties, they can be stored internally in the JavaScript object itself.

Map-an object that describes the kind of object and its layout. For example, maps are used to describe implicit object hierarchies for [fast property access](https://chromium.googlesource.com/external/github.com/v8/v8.wiki/+/60dc23b22b18adc6a8902bd9693e386a3748040a/Design-Elements.md).

Object groups
Each native objects group is made up of objects that hold mutual references to each other. Consider, for example, a DOM subtree where every node has a link to its parent and links to the next child and next sibling, thus forming a connected graph. Note that native objects are not represented in the JavaScript heap—that's why they have zero size. Instead, wrapper objects are created.

Each wrapper object holds a reference to the corresponding native object, for redirecting commands to it. In its own turn, an object group holds wrapper objects. However, this doesn't create an uncollectable cycle, as GC is smart enough to release object groups whose wrappers are no longer referenced. But forgetting to release a single wrapper will hold the whole group and associated wrappers
No file chosen
 Attach binaries by dropping them here or selecting them.
Set as a pre-release
This release will be labeled as non-production ready
 
Tagging suggestions
It’s common practice to prefix your version names with the letter v. Some good tag names might be v1.0.0 or v2.3.4.

If the tag isn’t meant for production use, add a pre-release version after the version name. Some good pre-release versions might be v0.2.0-alpha or v5.9-beta.3.

Semantic versioning
If you’re new to releasing software, we highly recommend to [learn more about semantic versioning.](http://semver.org/)

A newly published release will automatically be labeled as the latest release for this repository.

If 'Set as the latest release' is unchecked, the latest release will be determined by higher semantic version and creation date. [Learn more about release settings.](https://docs.github.com/repositories/releasing-projects-on-github/managing-releases-in-a-repository)