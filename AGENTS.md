# NowPlayingWidget agent guide

- Native Swift/WidgetKit app. Keep WidgetKit's snapshot/timeline rendering separate from the accessory app's Now Playing sampling and bridge. The bridge stays on localhost; do not widen its network exposure or add App Groups by default.
- Use the checked-in Xcode project, resolved Swift packages and pinned dependency versions. Avoid replacing the system Now Playing source casually; verify changes against current macOS hosts and preserve disclosure of platform limits.
- On macOS, reproduce the CI test:
```sh
xcodebuild -project NowPlayingWidget.xcodeproj -scheme NowPlayingWidget -destination 'platform=macOS' -onlyUsePackageVersionsFromResolvedFile -disableAutomaticPackageResolution CODE_SIGNING_ALLOWED=NO test
```
- Verify Release packaging, WidgetKit extension metadata and matching app/extension versions with [.github/workflows/ci.yml](.github/workflows/ci.yml). Actual refresh/audio behavior needs a real macOS session. Do not conflate an ad hoc signed test artifact with a notarized public release.
- Localize new user-facing strings in English, Brazilian Portuguese and Spanish with native resources when introducing UI text; do not translate track metadata.
