---
aliases:
  - Implement Symbiont 0.2.0
type:
  - "[Type Act](20260608023505)"
hasState: intended
isPartOf:
  - "[Project Implement Actors](01M3CYJ8N1S3B21FYGJ1MKHJMV)"
hasIntent: "Let people take part in Factors as actors from Neovim."
hasOutput:
  - "[Symbiont 0.2.0](01M63T4PG85PZ9XBSE7XDQNYJN)"
vetting: unread
---

## Follows

<!-- dataview-serializer-js:
const current = dv.current();
const pages = dv.pages();
const refers = (value, id) => String(value).replaceAll(".md)", ")").includes("(" + id + ")");
const places = pages.where(page => refers(page.type, "20260608023514")).array();
const outputs = (act, place) => refers(act.hasOutputPlace, place.file.name) || refers(act.hasOutputMapPlace, place.file.name) || refers(act.hasOutput, place.file.name)
  || refers(place.isOutputPlaceOf, act.file.name) || refers(place.isOutputOf, act.file.name);
const inputs = (act, place) => refers(act.hasInputPlace, place.file.name) || refers(act.hasInputCollectPlace, place.file.name) || refers(act.hasInput, place.file.name)
  || refers(place.isInputPlaceOf, act.file.name) || refers(place.isInputOf, act.file.name);
const follows = (later, earlier) => refers(later.follows, earlier.file.name)
  || refers(earlier.precedes, later.file.name)
  || places.some(place => outputs(earlier, place) && inputs(later, place));
dv.paragraph(pages
  .where(page => follows(current, page))
  .sort(page => page.file.aliases[0])
  .map(page => "- [" + page.file.aliases[0] + "](" + page.file.name + ")" + (page.hasState ? ": " + String(page.hasState).toLowerCase() : ""))
  .join("\n"));
 -->

## Precedes

<!-- dataview-serializer-js:
const current = dv.current();
const pages = dv.pages();
const refers = (value, id) => String(value).replaceAll(".md)", ")").includes("(" + id + ")");
const places = pages.where(page => refers(page.type, "20260608023514")).array();
const outputs = (act, place) => refers(act.hasOutputPlace, place.file.name) || refers(act.hasOutputMapPlace, place.file.name) || refers(act.hasOutput, place.file.name)
  || refers(place.isOutputPlaceOf, act.file.name) || refers(place.isOutputOf, act.file.name);
const inputs = (act, place) => refers(act.hasInputPlace, place.file.name) || refers(act.hasInputCollectPlace, place.file.name) || refers(act.hasInput, place.file.name)
  || refers(place.isInputPlaceOf, act.file.name) || refers(place.isInputOf, act.file.name);
const follows = (later, earlier) => refers(later.follows, earlier.file.name)
  || refers(earlier.precedes, later.file.name)
  || places.some(place => outputs(earlier, place) && inputs(later, place));
dv.paragraph(pages
  .where(page => follows(page, current))
  .sort(page => page.file.aliases[0])
  .map(page => "- [" + page.file.aliases[0] + "](" + page.file.name + ")" + (page.hasState ? ": " + String(page.hasState).toLowerCase() : ""))
  .join("\n"));
 -->
