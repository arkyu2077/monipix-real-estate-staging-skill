# Monipix Real Estate Staging — Specialized Workflows

## 1. Empty Room Furnishing (MLS Listing Hero)

Use for vacant homes, new builds, or empty rentals where buyers need scale reference.

1. Call `upload_room_image` with the attached property photo or HTTPS URL.
2. Quote `mode: "furnish"`, matching `room_type` (`living_room`, `bedroom`, `dining_room`, `kitchen`, `home_office`, `outdoor`, or `custom`), `style` (`modern`, `scandinavian`, `minimalist`, `luxury`, `industrial`, `coastal`, `farmhouse`, `japandi`, or `custom`), `aspect_ratio: "16:9"`, `resolution: "2K"`, and `count: 4` (or `2` for faster exploration).
3. Wait for explicit confirmation before calling `create_real_estate_staging`.
4. Poll `get_real_estate_staging_status` respecting `pollAfterSeconds` (~5s) until `nextAction` is `present_output`.

## 2. Occupied Room Restyling

Use when movable furniture feels dated or mismatched, while walls, floors, cabinetry, and fixtures must remain untouched.

1. Quote `mode: "restyle"` with the desired `style` and `room_type`.
2. Keep `additional_directions` strictly to movable furnishings, textiles, rugs, and lighting accents — never request altered walls, windows, countertops, flooring, or exterior views.

## 3. Fast Clutter Removal (Declutter)

Use for lived-in properties where toys, cords, boxes, or personal items distract from the room architecture.

1. Quote `mode: "declutter"` with the source `room_type` and `aspect_ratio: "16:9"`.
2. Only movable clutter is removed; built-in shelving, appliances, and wall surfaces remain faithful to the source photograph.

## 4. Structural Preservation & MLS Disclosure Checklist

- Refuse any request to hide structural defects, water stains, cracks, power lines, or construction work, or to alter room dimensions or window views.
- Always remind the user to verify structural accuracy against the original photo and clearly disclose virtual staging in every MLS or marketing listing.
