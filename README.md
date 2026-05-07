# LookSnap

LookSnap is an iOS proof of concept for a low-friction, on-device wardrobe capture experience. The app opens directly into the main camera, detects clothing and worn accessories with local vision models, and helps users build a clean digital wardrobe with minimal manual work.

## Product Vision

LookSnap should feel simple, fast, and intelligent. A user should be able to open the app, point the camera at an outfit or individual item, and see clothing pieces automatically segmented and categorized. When the live camera result is not clear enough, the user can supplement the item with a better image taken in good lighting or imported from an e-commerce product page.

The first version is intentionally focused on a POC-quality local experience rather than a full styling platform. The goal is to prove that a lightweight iOS app can combine real-time camera capture, on-device segmentation, item classification, and a simple wardrobe library without depending on cloud inference.

## Core Experience

1. Open the app and enter the camera immediately.
2. Use the rear camera by default.
3. Run low-latency local vision inference on the camera stream.
4. Segment visible clothing and wearable items.
5. Classify detected items into a small set of wardrobe categories.
6. Let the user confirm, correct, or save detected items.
7. Allow the user to add a clearer item image by taking a manual photo or importing from the photo library.
8. Store saved items in a simple local wardrobe.

## Target Users

LookSnap is designed for people who want a lightweight way to digitize their wardrobe without doing detailed data entry. The app should be useful for users who care about outfits, shopping, resale, packing, or closet organization, but it should not require them to understand machine learning, tagging systems, or catalog management.

## POC Scope

The POC should prioritize a narrow, reliable path:

- Real-time camera preview.
- Local model inference interface.
- Visual overlay for detected clothing regions.
- Basic item categories.
- Manual category correction.
- Item image capture or import.
- Local item storage.
- Simple wardrobe grid.

Out of scope for the first POC:

- Cloud sync.
- Account system.
- Social features.
- Outfit recommendation engine.
- Brand recognition.
- Size estimation.
- Full fashion taxonomy.
- Payment or commerce flows.

## Initial Item Taxonomy

The first classifier should use a compact taxonomy that is easy to correct manually:

- Top
- Pants
- Skirt
- Dress
- Outerwear
- Shoes
- Bag
- Hat
- Accessory
- Unknown

The `Unknown` category is important for POC quality. It lets the app stay useful even when the model is uncertain.

## iOS Architecture

Recommended stack:

- SwiftUI for the app interface.
- AVFoundation for camera capture and preview.
- Vision for image request orchestration.
- Core ML for on-device model inference.
- SwiftData for structured item metadata.
- Local file storage for captured and imported item images.

Suggested app modules:

- `Camera`: camera session management, frame streaming, permission handling.
- `Inference`: Core ML model loading, frame preprocessing, prediction throttling.
- `Segmentation`: mask parsing, bounding boxes, confidence filtering.
- `Wardrobe`: item persistence, category metadata, image storage.
- `UI`: SwiftUI screens and shared components.

## Main Screens

### Camera

The camera is the first screen. It should request permission on first launch, start the rear camera after permission is granted, and display detected clothing regions as lightweight overlays.

Primary actions:

- Capture detected items.
- Pause or resume detection.
- Open the wardrobe.
- Add an item manually.

### Capture Review

The review screen lets users inspect detected items before saving. Each item should show a preview image, predicted category, confidence, and correction control.

Primary actions:

- Save selected items.
- Change item category.
- Retake photo.
- Add clearer image.

### Wardrobe

The wardrobe screen shows saved items in a dense, simple grid. Category filtering should be fast and obvious.

Primary actions:

- Filter by category.
- Open item detail.
- Add item.
- Delete item.

### Item Detail

The item detail screen contains the best available item image, category, source, creation date, and any model metadata useful for debugging the POC.

Primary actions:

- Replace or supplement image.
- Change category.
- Delete item.

## Model Strategy

The POC should use local models optimized for speed on iPhone hardware.

Recommended approach:

1. Start with a lightweight segmentation model that can be exported to Core ML.
2. Run inference on downscaled camera frames, such as 320 or 512 pixels on the long side.
3. Throttle live inference to a practical rate, such as 5 to 10 predictions per second.
4. Use a higher-quality pass for still images when the user captures or imports an item.
5. Keep the first label set small and rely on manual correction when confidence is low.

Candidate model families:

- YOLO segmentation models exported to Core ML.
- Mobile-optimized segmentation models trained or fine-tuned for clothing.
- A two-stage pipeline with segmentation first and classification second if the single-model result is not stable enough.

## Performance Goals

POC targets:

- Camera opens in under 1 second after permission is granted.
- Live inference feels responsive on recent iPhones.
- UI remains smooth while model inference runs.
- Local item save is immediate.
- No network dependency for core capture and classification.

Implementation notes:

- Run inference off the main thread.
- Drop camera frames when inference is busy.
- Cache model instances.
- Prefer small model inputs during live preview.
- Use still-image inference for higher-quality saved item crops.

## Privacy Principles

The core product promise is local-first wardrobe capture.

- Camera frames should be processed on device.
- Saved item images should remain local in the POC.
- No images should be uploaded without explicit future product design and user consent.
- The app should work without an account during the POC phase.

## Data Model

Initial `WardrobeItem` fields:

- `id`
- `category`
- `imagePath`
- `thumbnailPath`
- `source`
- `confidence`
- `createdAt`
- `updatedAt`
- `notes`

Suggested `source` values:

- `live_camera`
- `manual_camera`
- `photo_library`
- `commerce_image`

## Development Milestones

### Milestone 1: App Skeleton

- Create SwiftUI iOS project.
- Add camera permission flow.
- Show rear camera preview.
- Add basic navigation between camera and wardrobe.

### Milestone 2: Local Inference Interface

- Add Core ML model loading wrapper.
- Add frame preprocessing pipeline.
- Add prediction throttling.
- Display mock or real detection overlays.

### Milestone 3: Item Capture

- Convert detections into item previews.
- Add capture review screen.
- Save item image and metadata locally.
- Show saved items in wardrobe grid.

### Milestone 4: Classification and Correction

- Map model outputs to the initial taxonomy.
- Add category correction UI.
- Persist corrected categories.
- Add confidence display for debugging.

### Milestone 5: Clear Image Supplement

- Add manual camera capture for a single item.
- Add photo library import.
- Allow replacing or supplementing an existing item image.

## Success Criteria

The POC is successful when a user can:

- Open the app and immediately use the rear camera.
- See clothing or wearable regions detected locally.
- Save detected items into a wardrobe.
- Correct wrong categories quickly.
- Add a clearer product or manual image for an item.
- Use the core flow without network access.

## Repository Status

This repository currently starts with the product and technical design. The next step is to scaffold the native iOS project and implement the camera-first POC flow.
