# Publisher startup bandwidth

`RoomOptions::publisher_bitrate` optionally sets the publisher connection's initial bandwidth estimate and min/max constraints. It can shorten the ramp toward the expected capacity on a known link; it does not guarantee throughput or first-frame latency. Congestion control continues to adapt. A large start or minimum can overload a narrow link.

```cpp
livekit::RoomOptions options;
options.publisher_bitrate = livekit::PublisherBitrate{
    7'500'000, std::nullopt, 16'000'000};
// Pass options to Room::connect as usual.
```

All values are bits per second. Set at least one field, use values from 1,000 through 2,147,483,647, and keep `min <= start <= max` for fields that are present. Start must be a multiple of 1,000. Invalid configurations fail in the Rust core before signaling. Omitting the entire configuration preserves the existing automatic policy. Omitting start preserves the automatic SDP hint even when a min or max is set.

The core applies constraints before each newly created publisher's first offer, including an early single-PC join, a fallback publisher, and a full reconnect. Renegotiation and signaling resume do not explicitly rewrite the estimate. WebRTC retains the initial estimate and may reapply it when the network route changes. These are connection settings, independent of an individual track's encoding cap.

Build the wrapper and its pinned Rust FFI together. Both must support the publisher bandwidth fields in the RoomOptions protocol.

## Validation

`RoomOptionsTest.PublisherBitrate*` checks optional presence, distinct values, invalid values reaching core validation, and the literal public wire field. Its bounded serialization benchmark records default/configured nanoseconds per call in Google Test XML, with no timing threshold. It measures wrapper overhead only. `RoomTest.PublisherBitrateFailureReleasesRoomState` repeats failed connects and checks listener/room state cleanup.

Run through the standard SDK workflow (`source scripts/set-test-tokens.sh`, `./build.sh debug-tests`), then select these tests with `ctest --test-dir build-debug -R PublisherBitrate --output-on-failure`. Rust tests execute real WebRTC offers for default, explicit, cap-only, early join and replacement connections, verify no rewrite during renegotiation, and reject invalid constraints before signaling.

Network acceptance remains separate: compare unset/configured settings on the same source, codec, track cap and link; record first decodable frame, sender bandwidth estimate, loss, queueing and bitrate ramp. Include a constrained link, signaling resume and full reconnect. Do not infer cold-start performance from serialization timings or the presence of an SDP hint.
