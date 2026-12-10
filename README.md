# Travellify

An on-trip companion for iPhone. Each trip keeps its travel documents, a packing list and a day-by-day itinerary in one place, and all of it works offline.

It's built for the moments that matter on the road: showing your passport scan at border control, checking the packing list the night before you leave, glancing at today's plans over breakfast.

<!-- Screenshot / screen recording goes here -->

## Features

- **Trips:** create a trip with dates and several destinations. Upcoming and past trips are listed separately, and deleting a trip removes everything in it.
- **Documents:** scan with the camera (VisionKit), import from Photos or the Files app, then view full screen with pinch-to-zoom (PDFs page by page). Rename and delete documents. Files are stored on disk, not in the database.
- **Packing list:** items grouped into categories. Swipe to check an item off or back on, and a progress bar shows how much is packed.
- **Itinerary:** activities with time, location and notes, grouped by day, with the next one up highlighted.
- **Reminders:** optional local notifications for each activity and each trip. They are scheduled within iOS's limit of 64 pending notifications, and permission is asked for only when you turn on your first reminder.

## Built with

- **SwiftUI + SwiftData**, Swift 6 with strict concurrency
- **iOS 26:** native Liquid Glass components, SF Symbols and system colours
- **Local-first:** no backend, no account and no network calls. The data model is ready for CloudKit sync later.
- **Apple frameworks only:** VisionKit, PhotosUI, PDFKit, UserNotifications
- **116 tests** with Swift Testing

## How it was made

I designed the whole app in Figma and built it with [Claude Code](https://claude.com/claude-code).

The work was planned up front: requirements, a 9-phase roadmap and a written plan for each step. Each plan was then built, tested and checked before moving on. The planning docs are in [`.planning/`](.planning).

## Status

Work in progress. The core features (phases 1–6) are done. Phase 7, the redesign to my Figma mockups, has finished Trips, Documents and Packing; Activities is next. After that come UI fixes, testing and a TestFlight beta.

## Run it

1. Open `Travellify.xcodeproj` in **Xcode 26** or later.
2. Pick an iPhone simulator or device running iOS 26.
3. Run (⌘R). Run the tests with ⌘U.
