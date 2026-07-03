Building a complex library in Obsidian that scales beautifully—while maintaining a clean, highly functional graph view—requires a deliberate balance between structured hierarchy and fluid network connections.

If you lean too hard on folders, your graph becomes disconnected. If you lean too hard on tags or raw links without structure, your graph turns into a giant, unreadable "hairball."

Here is how to strategically combine Obsidian’s core capabilities to build a resilient, highly visible library.

1. Folders: Structural Domains (The Skeleton)
Folders should not be used for granular categorization. Instead, use them strictly to define the type or status of a note, keeping your folder tree shallow (no more than 2–3 levels deep). A highly effective approach is using a high-level framework like PARA (Projects, Areas, Resources, Archives) or a functional setup:

00_System/: Templates, attachments, assets, and scripts.

10_Inbox/: Fleeting notes, raw captures, and temporary files.

20_Notes/: The core library (or split into broad categories like Concepts/, Sources/, People/).

Impact on Graph View: Folders give you the ability to color-code broad domains in your graph settings, allowing you to instantly visually separate system files or raw inputs from your core knowledge.

2. Tags: Global Metadata & Status (The Filters)
Tags are best used for utility, status, and object types, rather than topics. If you use a tag for #machine-learning, it creates a massive node in your graph that lacks semantic meaning. Instead, use links for topics and tags for metadata.

Sub-tags for Status: #status/seed, #status/growing, #status/evergreen

Sub-tags for Note Types: #type/source, #type/concept, #type/person

Impact on Graph View: Tags can be toggled on or off in the graph filters. By color-coding tags like #status/seed (e.g., yellow) vs #status/evergreen (e.g., vibrant green), you can visually assess the maturity of your library at a glance.

3. MOCs & Links: Topic Maps (The Hubs & Spokes)
To keep the graph from becoming a chaotic mess of isolated notes, use Maps of Content (MOCs) or Index notes. An MOC is simply a note that acts as a curated hub for a specific topic, linking out to individual concept notes.

Direct Links ([[Note Name]]): Use these inside sentences to connect related concepts (e.g., "This relies on [[Vector Embeddings]]").

Structural Links: In individual notes, always include a link back to its parent topic or MOC at the top or bottom (e.g., Topic: [[Data Engineering]]).

Markdown
# Data Engineering MOC
Shared hub for core data architecture concepts.

## Core Concepts
* [[Data Pipelines]]
* [[ETL vs ELT]]
* [[Storage Frameworks]]
Impact on Graph View: This creates a clean "Hub and Spoke" visual hierarchy. Your MOCs will naturally grow into larger, highly visible anchor nodes, while individual notes cluster neatly around them.

4. Block & Page References: Granular Context (The Connectors)
When building a complex library, you often want to reference a specific insight without duplicating it.

Page Previews ([[Note Name#Section]]): Link directly to a specific header in another note.

Block Transclusion (![[Note Name#^blockid]]): Embed a precise sentence or paragraph from one note into another.

Impact on Graph View: Standard section links (#) still draw a line between the two notes on the graph, maintaining the structural connection. Block embeds (!) pulling data dynamically keep your graph clean by preventing the need to create dozens of tiny, fragmented notes just to share a single point.

5. Optimizing the Graph View Settings
The Graph View is only as good as your filters and forces. To turn a messy graph into a highly visible roadmap, open your Graph Settings and apply these configurations:

Filters
Turn off Attachments: Uncheck "Attachments" so images and PDFs don't clutter your network.

Turn off Existing Files (Optional): If you have a lot of dead links you haven't created yet, unchecking "Existing files" keeps the focus on real content.

Groups (Color-Coding)
Create rules using search queries to make the graph scannable:

path:20_Notes -> Blue (Core Knowledge)

tag:#status/evergreen -> Green (Polished Ideas)

tag:#type/person -> Purple (Network Contacts)

file:MOC -> Red & Larger text (Your Hubs)

Forces
Repulsion: Crank this up slightly. It pushes nodes further apart, opening up white space so you can actually read the note titles.

Link Force & Distance: Adjust these so tightly connected clusters group tightly together, while weaker, cross-disciplinary links stretch elegantly across the screen.

By restricting folders to broad structural boundaries, using tags for note health/type, and relying heavily on MOCs and internal links for topics, your Obsidian graph will naturally self-organize into a highly legible, beautifully clustered constellation of your mind.