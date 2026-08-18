# RFC: Native subtitle layout snapshots in mpv

Status: draft for mpv maintainer discussion

Related work:

- [Implementation draft](https://github.com/serjflint/mpv/pull/1)
- [libass text metrics discussion](https://github.com/libass/libass/issues/825)

## Decision requested

Should mpv expose the latest structured layout of the primary text subtitle
through libmpv, JSON IPC, and Lua?

The proposed extension is opt-in and observes the subtitle render mpv already
selected. It does not add a second subtitle renderer or change subtitle pixels.
It retains a bounded, immutable copy containing parsed event text,
shaping-aware text ranges, semantic rectangles, coordinate provenance, and
player identity, then exposes latest-state revision, fetch, and validation
interfaces.

## Summary

mpv clients can read subtitle text and can draw overlays, but they cannot ask
where the native subtitle renderer laid out particular text ranges.
Applications that need text selection, word lookup, accessibility, or
renderer-aware interaction must currently run a shadow renderer. That second
pipeline can disagree with mpv on ASS parsing, font selection, shaping,
wrapping, collision placement, timing, and output geometry.

The proposed `--subtitle-layout=yes` option asks the primary libass subtitle
renderer to return semantic layout from the same render call that produces
normal subtitle images. mpv copies the bounded result while it is valid,
attaches the media, track, time, and OSD coordinate space that produced it, and
publishes the latest coherent snapshot through a command. A monotonic property
wakes clients when the state changes; a lightweight command checks whether a
fetched snapshot is still current.

This is a selected-output-render contract. It reports the layout mpv chose for
the ordinary OSD output path, not confirmation that a video backend uploaded or
physically presented the frame.

## Components and terminology

The design crosses four components:

1. **Subtitle decoder.** mpv sends authored ASS directly to libass. Text
   formats such as SubRip are converted to ASS events and rendered by the same
   engine. The source codec remains known to mpv.
2. **libass layout.** The proposed libass API returns parsed logical text and
   shaping-aware layout units from the same call that returns subtitle images.
   A unit can cover multiple Unicode scalar values.
3. **Retained snapshot.** libass owns its result only until the next render
   call, so mpv synchronously copies it into one immutable, bounded
   latest-state object.
4. **Client.** Lua, JSON IPC, and libmpv clients observe a revision and fetch
   the current object. They tokenize the returned text themselves and map their
   ranges to renderer units.

```text
subtitle track -> decoder/converter -> libass render -> subtitle images
                                           |
                                           +-> layout units
                                                   |
                                                   v
                                      retained mpv snapshot
                                                   |
                                      Lua / IPC / libmpv client
```

Terms used below:

- **layout unit**: one renderer positioning unit, either a HarfBuzz shaping
  cluster or one scalar under libass's simple shaper;
- **logical rectangle**: pre-transform typographic geometry after wrapping and
  collision placement;
- **ink rectangle**: an axis-aligned bound around one transformed fill outline
  before clipping, blur, border, shadow, karaoke masks, and composition;
- **bitmap bounds**: final whole-event emitted image bounds;
- **authoritative render**: a render path whose coordinate and temporal meaning
  this API defines;
- **revision**: a process-local counter for the latest client-relevant layout
  state;
- **snapshot ID**: an opaque process-local identity for one immutable
  successful response.

## Goals

- expose the primary native text renderer's actual parsed text and layout
  decisions;
- represent complex shaping without inventing boxes for individual characters;
- preserve simultaneous event identity and renderer order;
- provide enough coordinate and player identity for safe external hit testing;
- bound work and retained memory for untrusted subtitle input;
- work across Lua, JSON IPC, and libmpv without exposing libass pointers;
- retain ordinary subtitle rendering on builds without the new libass
  capability.

## Non-goals

- replacing mpv's subtitle renderer;
- tokenizing text into words or application-specific objects;
- exact per-layout-unit post-clip visible pixels;
- bitmap subtitle geometry;
- secondary subtitles, `vf=sub`, stereo, or interpolated intermediate layouts
  in the proposed contract;
- a lossless event for every render frame;
- proof of backend upload, display timing, or physical scanout.

## User-visible API

### Enablement

```text
--subtitle-layout=<yes|no>
```

Collection is disabled by default. `yes` enables it for the selected primary
text subtitle track. The option does not change track selection, ASS override
behavior, subtitle-format preference, or normal images.

The option, commands, and revision property exist on every build. A build
linked against stock or an incompatible libass reports `unsupported-build`,
allowing scripts to discover support from the result rather than from mpv
version checks or missing-command errors.

### Revision property

```text
subtitle-layout-revision
```

This read-only integer changes whenever a client-relevant field of the latest
state changes, including text, ranges, geometry, event order or timing,
coordinate space, track or media identity, capabilities, availability, or
status.

Observation is level-triggered and coalesced. It promises that a client can
fetch the latest coherent state, not that every render produces a distinct
notification. Render timestamps are immutable provenance for the render that
first produced a semantic snapshot; a later equivalent render does not replace
it merely to advance timestamps.

The render thread does not invoke client-property callbacks. mpv propagates the
changed revision through its normal core event/tick machinery.

### Snapshot command

```json
{"command":["subtitle-layout","primary"]}
```

`track` defaults to `primary`; no other value is supported. The equivalent
named command node for Lua or `mpv_command_node()` is:

```lua
mp.command_native({_name="subtitle-layout", track="primary"})
```

The command returns the retained state. It never rerenders and no libass-owned
pointer crosses the client boundary.

Every result contains:

- `available`;
- `status`;
- `capabilities`;
- effective `limits`;
- `revision`.

`available` is true exactly when `status` is `ok`. A successful response also
contains an immutable snapshot:

```json
{
  "available": true,
  "status": "ok",
  "capabilities": [
    "events",
    "unit-logical-rects",
    "unit-ink-outline-rects",
    "event-bitmap-bounds"
  ],
  "limits": {
    "max_events": 64,
    "max_text_bytes": 1048576,
    "max_units": 4096,
    "max_outlines": 16384,
    "max_outline_points": 65536,
    "max_bitmap_pixels": 16777216,
    "max_ink_rects": 8192,
    "max_retained_bytes": 1048576
  },
  "revision": 84,
  "snapshot_id": "g7-r84",
  "media": {
    "playlist_entry_id": 41
  },
  "track": {
    "id": 2,
    "decoder_generation": 7,
    "format": "subrip",
    "layout_engine": "libass",
    "layout_unit_mode": "harfbuzz-cluster"
  },
  "time": {
    "render_video_pts": 1.501,
    "render_subtitle_pts": 1.751,
    "event_domain": "subtitle"
  },
  "space": {
    "name": "osd",
    "width": 3024,
    "height": 1898,
    "margin_top": 0,
    "margin_bottom": 0,
    "margin_left": 0,
    "margin_right": 0,
    "display_par": 1.0,
    "rect_semantics": "half-open",
    "render_origin": "output-render"
  },
  "events": [
    {
      "id": "e0",
      "order": 0,
      "start": 1.0,
      "end": 3.0,
      "text": "日本語",
      "text_index_unit": "utf8-byte",
      "units": [
        {
          "start": 0,
          "end": 3,
          "line": 0,
          "logical_rects": [
            {"x": 99, "y": 696, "w": 20, "h": 56}
          ],
          "ink_rects": [
            {"x": 100, "y": 700, "w": 18, "h": 51}
          ]
        }
      ],
      "bitmap_bounds": {"x": 98, "y": 698, "w": 24, "h": 55}
    }
  ]
}
```

### Response semantics

`media.playlist_entry_id`, `track.id`, and `track.decoder_generation` identify
the playing file and decoder instance that produced the snapshot. `snapshot_id`
is opaque and meaningful only within one mpv process. Event IDs are local to
one snapshot; clients must not treat them as source cue IDs.

`track.format` is the decoded input codec, while `track.layout_engine` names
the geometry producer. `layout_unit_mode` is `harfbuzz-cluster` for complex
shaping or `simple-scalar` for the simple shaper.

Event `text` is libass's parsed logical UTF-8, not raw cue bytes and not the
concatenated `sub-text` property. Unit `start` and `end` are half-open UTF-8
byte offsets into their owning event. Units are ordered in logical text order
and cover the complete returned text. Clients tokenize each event independently
and select all units intersecting a token range.

Events are returned in renderer order. `order` supports deterministic
cross-event hit testing without exposing ASS `ReadOrder`. The API does not
expose per-unit paint order inside one event; clients choose a deterministic
policy for overlapping unit rectangles.

Event times and `render_subtitle_pts` use the subtitle/libass clock. mpv maps
the video clock to that clock using the active subtitle delay, speed, and
playback-direction transforms; clients compare event times with
`render_subtitle_pts`, not directly with `render_video_pts`. A null `end` means
the duration is unknown. The timestamps identify the render that produced the
snapshot, not the later command fetch.

Rectangles are half-open in the reported OSD coordinate space. The accepted
width, height, margins, and display pixel aspect ratio describe the actual
render configuration. Clients embedded in another window or surface must map
pointer coordinates to OSD coordinates themselves.

`logical_rects` contain typographic boxes. `ink_rects` contain bounds of
pre-clip transformed fill outlines and can be empty. `bitmap_bounds` is either
the final whole-event image union or null. These fields intentionally expose
different geometry stages instead of calling all of them “visible pixels.”

### Availability states

- `ok`: a coherent snapshot is available;
- `disabled`: collection is disabled by option;
- `unsupported-build`: linked libass has no compatible layout API;
- `unsupported-format`: the source format is neither ASS nor SubRip;
- `unsupported-render-mode`: the current output path has no defined layout
  contract;
- `no-authoritative-render`: no playing file, selected track, or eligible
  output render exists yet;
- `empty`: an eligible output render contained no active layout event;
- `limit-exceeded`: collection exceeded an aggregate bound;
- `collection-failed`: layout collection or retained copying failed;
- `stale-identity`: the retained media or track no longer matches player state.

Unavailable responses do not contain events or a snapshot ID. Builds without
compatible libass return empty capabilities and an empty limits map. A limit or
collection failure never suppresses normal subtitle images.

### Validation command

```json
{"command":["subtitle-layout-valid","g7-r84"]}
```

The named form is:

```json
{"_name":"subtitle-layout-valid","snapshot_id":"g7-r84"}
```

The command returns true only if the exact snapshot is still retained and its
playing playlist entry, selected primary subtitle track, decoder generation,
and revision remain current. Missing, malformed, replaced, or mismatched IDs
return false.

This is a point-in-time check, not a lock around an external client's UI
update. State can change after the reply. Clients tag installed geometry with
its revision, discard it when the observed revision changes, and may validate
immediately before installation to narrow the fetch-to-publish race.

## Retention and invalidation

mpv copies the libass result synchronously before the renderer-owned lifetime
ends. The retained object is replaced atomically. Repeated fetches return
identical data while its snapshot ID and revision remain current.

Any change capable of altering a returned field invalidates or replaces the
object before stale geometry can be reported as current. This includes seek,
file transition, primary subtitle track or decoder replacement, subtitle
disable, output resize or reconfiguration, relevant subtitle-render options,
transition to an unsupported render mode, and teardown.

Screenshot, thumbnail, capture, and probe renders do not replace the ordinary
output snapshot. Paths that cannot identify a supported origin invalidate it
instead of publishing approximate coordinates.

## Render-path scope

The defined positive path is the ordinary primary-subtitle OSD output render.

- `vf=sub` is excluded because it renders into a filtered frame that may wait
  in a queue while a different frame is displayed. Correct support would carry
  layout as frame side data and publish it with that frame.
- Stereo is excluded because one rectangle set cannot describe both eye
  transforms.
- Interpolated or subtitle-blended intermediate renders are excluded because
  the last rendered subtitle surface need not be the temporal mix shown by the
  output.
- Secondary subtitles are excluded because the snapshot has one selected-track
  identity and the implementation collects only the primary track.
- Bitmap subtitle decoders are excluded because they have no libass logical
  text/layout units.

`render_origin=output-render` means mpv selected this render for the normal
output path. It does not promise successful texture upload, backend
presentation, or physical scanout. Adding such a guarantee would require
acknowledgement from a later video-output boundary.

## Text formats

The initial contract applies only to authored ASS and SubRip. ASS events enter
the renderer directly. SubRip is converted to ASS events before using the same
layout API. The response preserves the original codec name in `track.format`
and returns post-conversion, post-ASS-parse text.

Conversion can merge simultaneous source cues, omit whitespace-only cues, and
produce an unknown end time. The snapshot therefore exposes renderer events and
nullable timing rather than claiming stable source cue identity. Other text
codecs that reach libass remain unsupported until their converter-specific
semantics are validated.

## Client algorithm

A client normally:

1. observes `subtitle-layout-revision`;
2. coalesces notifications and fetches `subtitle-layout` on its own client/IPC
   connection;
3. checks `status`, capabilities, and the returned identity;
4. tokenizes each event's returned text;
5. converts token code-point offsets to UTF-8 byte offsets;
6. selects all intersecting layout units and unions the desired rectangles;
7. applies event order for cross-event overlaps and its own deterministic
   within-event policy;
8. optionally intersects semantic rectangles with the OSD viewport;
9. validates immediately before installing geometry;
10. discards installed geometry on the next revision.

A client must not parse raw ASS to recreate the returned text, reconcile
against `sub-text`, assume IDs survive a new snapshot, or split one shaping
unit into invented character boxes.

Clamping a full logical or ink box to the viewport is a valid semantic hit-test
policy. It can leave an authored clipped or scrolling portion interactive. A
client requiring exact post-clip visibility must not infer it from this API.

## Threading, bounds, and failure isolation

Subtitle input is untrusted. Collection is bounded in libass and again while
mpv converts outlines to rectangles and retains the response. The
implementation's effective limits are returned by the command; they are
implementation values, not protocol constants.

The current implementation uses aggregate maxima of 64 events, 1 MiB text,
4,096 units, 16,384 outlines, 65,536 outline points, 16 MiB bitmap pixels
considered during collection, 8,192 emitted ink rectangles, and 1 MiB retained
allocation. It uses checked arithmetic and rejects the complete layout rather
than returning a partial tree.

mpv replaces a retained immutable object under the OSD lock. Fetch acquires one
reference in O(1) while holding that lock, then constructs and serializes the
client response after releasing it. Replacement retires mpv's reference; an
in-flight fetch keeps the older object alive until serialization finishes.
Validation copies only identity metadata, not geometry. Revision reads may race
with replacement; the fetched snapshot carries its own coherent revision.

When collection is disabled, mpv calls ordinary `ass_render_frame` and performs
no layout copy. A layout limit, incompatible library, or allocation failure
affects only the observation surface.

## Build compatibility

The feature is compiled only when the linked libass provides the required
exported symbol, record fields, and function signatures. The check is a
compile-and-link probe, not a header-only assumption. A stock or future
source-incompatible libass selects the existing rendering path rather than
failing the mpv build.

The client response uses named map fields. Consumers ignore unknown fields and
check the capabilities they need. Optional fields and capabilities can be added
without changing existing meanings. An incompatible schema requires a
separately named command rather than reinterpretation.

## Evidence

The implementation draft has been built and exercised on macOS and Linux with
both a compatible libass and the stock/incompatible fallback. Tests cover:

- real authored ASS and converted SubRip snapshots through the output-render
  path;
- shaping-aware ranges, simultaneous event ordering, nullable converted end
  times, and coordinate metadata;
- enabled, disabled, unsupported-build, empty, limit, failure, and
  unsupported-render states;
- seek, file, track, decoder, resize, option, and teardown invalidation;
- screenshot/capture non-publication and render-origin filtering;
- revision observation and stale snapshot validation;
- repeated replacement and teardown under AddressSanitizer,
  UndefinedBehaviorSanitizer, and LeakSanitizer;
- ordinary subtitle playback and stock-libass builds with the feature absent.

At the current maximum of 4,096 units, the measured JSON response is 742,550
bytes. Twenty warm Linux fetches averaged 62.049 ms with a 79.326 ms maximum.
Two hundred maximum-size fetches during continuous animated snapshot
replacement passed both normally and under ASan/UBSan. The command is therefore
a revision-driven synchronous snapshot fetch, not an interface clients should
poll while the revision is unchanged.

The corresponding libass tests verify that collection does not change ordinary
rendered-image hashes. The implementation evidence does not claim
backend-confirmed presentation or portable performance at the maximum payload
size.

## Alternatives considered

### Expose more text properties to Lua

Insufficient. Existing text/state properties do not retain renderer unit
identity, event partitioning, collision-adjusted geometry, or the coordinate
space of the render.

### Expose raw `ASS_Image` records

Rejected. They contain final bitmap placement after parsed text and layout-unit
provenance have been lost, and they would expose renderer-specific ownership
through mpv's public boundary.

### Use `osd-overlay` bounds

Rejected. That API measures separately supplied overlay content, not the native
subtitle render. It returns a union bound and can choose different fonts,
parsing, wrapping, and collision behavior.

### Run a color-coded or otherwise instrumented shadow renderer

Useful as a test oracle, not as the public architecture. It duplicates
rendering, needs application-specific identity encoding, and can diverge from
the native render it is intended to describe.

### Push every snapshot as an event

Rejected. Animated subtitles can produce a render-rate stream and flood client
queues. Revision plus pull gives bounded latest-state semantics.

### Return an opaque handle with range queries

Possible later, but it requires server-side handle retention, stale-handle
behavior, cancellation, and additional commands. One bounded snapshot is
simpler to inspect and already has implementation evidence.

## Dependency and project boundary

mpv depends on libass for the renderer facts; it should not reconstruct them by
parsing ASS or inspecting bitmaps. The companion libass proposal owns
parsed-text, shaping-unit, geometry-stage, ordering, lifetime, and failure
semantics. This proposal owns build detection, bounded retention, player
identity, render origin, coordinate provenance, revision, validation, and the
client-facing node schema.

The libass capability is useful without mpv, and mpv continues to work without
it. The two projects can therefore review their public boundaries
independently. Merging and enabling the mpv capability remains conditional on
an accepted compatible libass contract and CI coverage for that dependency;
builds without it retain the ordinary subtitle path.

## Questions for maintainers

1. Do `--subtitle-layout`, `subtitle-layout`, `subtitle-layout-valid`, and
   `subtitle-layout-revision` fit mpv naming conventions, or should they use
   the existing `sub-*` namespace as `--sub-layout`, `sub-layout`,
   `sub-layout-valid`, and `sub-layout-revision`?
2. Is selected `output-render` provenance sufficiently precise for this
   capability, given the explicit exclusion of backend presentation guarantees?
3. Is one bounded latest-state response preferable to an opaque handle and
   range-query interface?
4. Should the public response keep all three geometry meanings, or omit any
   until a client asks for it?
5. Are the explicit unsupported paths the right boundary for the first public
   implementation?

## Publication notes

Because this is intrusive and adds public interfaces, it should first be raised
on `#mpv-devel`, then submitted as an implementation-backed `[RFC]` pull
request if maintainers agree with the direction. The pull-request description
should state the dependency on the companion libass proposal, list tested and
untested configurations, and disclose the use of AI-assisted research and
drafting as required by mpv's contribution rules. The submitter remains
responsible for understanding and defending every part of the change.
