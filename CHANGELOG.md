# Changelog

## [Unreleased]

### Added
- **Manual IP Input**: New pairing capability for devices that cannot be discovered via mDNS
  - Discovery method selection view allowing users to choose between automatic and manual discovery
  - Manual IP input form with real-time connection validation
  - Support for password-protected devices with authentication flow
  - Enhanced pairing flow with comprehensive error handling
  - Full internationalization support for 12 languages
- **Contributors**: CyB0rgg <dev@bluco.re>

### Fixed
- **Critical SSE Connection Bug**: Fixed `onSettings()` method in `KonnectedDevice.ts` that was breaking real-time updates for manual devices
- **Sync Status UX**: Changed confusing "Not Synced" label to intuitive "Sync Issue"
  - Before: "Not Synced: No" (confusing double negative)
  - After: "Sync Issue: No" (clear - no sync issue means synced)

### Changed
- Enhanced device initialization for manual devices with proper connection triggering
- Updated pairing sequence to include new discovery method selection
- Added localization strings for new UI elements in all supported languages

### Technical Details
- **Files Modified**: 18 files (7 core + 12 locale files)
- **Files Added**: 4 new files (2 pairing views + changelog + documentation)
- **Backward Compatibility**: 100% - no breaking changes
- **Network Support**: Now works with complex network setups, VLANs, and firewalls
- **Internationalization**: Complete support for EN, NL, DE, FR, ES, IT, SV, NO, DA, PL, RU, KO