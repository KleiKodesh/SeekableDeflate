# SeekableDeflate

Managed, seekable deflate (zran-style checkpoints) + zip-entry location. Consumed by FastDocView
as a sibling-folder `ProjectReference`. No NuGet.

- Fully managed: no P/Invoke, no reflection, `IsAotCompatible` on; net48 + net10.0 must build.
- **Speed: fix the implementation, never hide it** - no threading / pipelines / parallel loops.
  Hot loop follows zlib `inflate_fast` / libdeflate (~350-450 MB/s from the first call; .NET
  zlib ~770 MB/s). Next lever, not done: hand the span after a checkpoint to .NET `DeflateStream`
  as a synthetic stream (stored block with the window + re-shifted remaining bytes).
- Verify format facts in RFC 1951 / zlib source, never from memory.
- Byte-exact vs .NET `DeflateStream` on every change (`SeekableDeflate.Tests` -> ALL PASSED);
  breaking FastDocView's harness (`FastDocView.Tests -- --real`) means not done.
- QA before each commit; failed build stops the commit; commit as you go; author KleiKodesh,
  no Co-Authored-By.
- Rejected, don't re-propose: ZLibDotNet 0.1.1 (mis-decodes), .NET DeflateStream (no resume API).
