# OSK.Hub

Welcome to the Hub! This is meant to serve as the primary location for documentation on most systems developed in the OSK organization, primarily serving to describe and document the higher level, in-depth aspects of domains, architecture & design, etc. Documentation at the repository level will serve detailing more specific details that might be helpful to updating, maintaining, or specific use cases/setup details

Note: Information in this repository will be up to date with the latest APIs, SDKs, etc. as there is no current documentation history configured.

## 📖 Documentation Pages
For further information about these systems, please visit the **[Docs Page](https://opensourcekingdom.github.io/OSK.Hub/)** (or check the `/docs` folder).

### Documentation Updates

The current setup for the project is geared towards allowing sections, pages for each sections, and potential sub-pages if complexity requires. A sidenav yaml configuration is utilized in order to allow side bar navigation, and thus new pages should be added using a standard format to be displayed.

To add a new page and related information:
- Add any newly required sidebar options to `_data/sidenav.yml`
  - Data is expected in the following format:
  ```
  section-name:
    title: Required
    header: Optional
    group: Optional
    label: Required with group
    pages:
      - page-id: id-of-page
        title: Optional
        url: /path/to/file
        subpages:
          - page-id: id-of-page
            title: Optional
            url: /path/to/file 
  ```
   - The section name is the root level id that a page will use to be associated with a specific section's side bar
   - Title is required for sections
   - Section Headers are optional, if not set then the default header will be 'Content'
   - Sections with the same group are shown together in a dropdown above the side bar, using their labels. See [Petra Documentation](#petra-documentation)
   - Page id is required for pages
   - Page titles are optional, defaulting to the page-id, if not set
   - Page url is required and must be a valid path to a document
   - Subpages are optional, and are listed under their parent page. If the parent has no url, it is only shown as a heading
- Add a markdown file to /the/path/required and then provide the needed page header information for it to display as expected:
  ```
  layout: default
  section-id: highlights
  page-id: Cryptography
  ```
  - The section id MUST be one of the root property names in the sidenav data
  - page-id MUST be a page-id in the sidenav data

### Petra Documentation

The Petra docs are split into a section for the core libraries and a section for each engine integration. Readers switch between them with the dropdown above the side bar:

| Section id | Label | Location | What it covers |
|---|---|---|---|
| `petra` | Core Library | `docs/systems/petra/` | The concepts, APIs, and examples that apply to every engine, as well as the roadmap |
| `petra-godot` | Godot | `docs/systems/petra/godot/` | What the Godot integration adds, and how to set it up |

The dropdown keeps readers on the same topic by looking for the same `page-id` in the other section. If there isn't one, it opens the first page of that section, which should be its overview.

To add or update a library:
- Add the core page to `docs/systems/petra/` and to the `petra` section in `_data/sidenav.yml`. Keep engine specific details out of it
- If the library has an engine integration, add a page with the **same file name and `page-id`** to that engine's directory and section. Only cover what the integration adds, and link to the core page for the concepts
- Link to each engine page from an `Engine Support` section at the end of the core page
- Only link the source and packages that a page is about, i.e. the core page does not link to the Godot package. The core page links to the repository, and an engine page to the integration's folder in it, e.g. `OSK.Petra.Settings/tree/main/src/OSK.Petra.Godot.Settings`
- If the library has its own documentation site, link to it from the core page, above the `Engine Support` section
- Update the roadmap if the status of the library changed

If something only exists for an engine (e.g. Godot's Framework and Primitives), only add it to that engine's section.

To add a new engine:
- Add a `petra-{engine}` section to `_data/sidenav.yml`, with `group: petra` and the engine's name as the `label`. It is added to the dropdown automatically
- Add an `overview.md` to `docs/systems/petra/{engine}/`, and make it the first page of the section
- Add a page for each library the engine supports, as described above
