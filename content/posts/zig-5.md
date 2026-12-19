---
title: "3. Implementing a (naive) Byte Pair Encoding (BPE) Tokenizer in Zig"
date: 2026-12-09T19:19:02Z
draft: false
description: "Writing a naive BPE tokenizer in Zig: loading the vocab and merges from a GGUF file, encoding text with byte fallback, and decoding IDs back to text."
---

This continues from [part 2]({{< ref "zig-4.md" >}}) of the [ZigLM series]({{< ref "zig-1.md" >}}).

The purpose of a tokenizer is to `encode` input text into a list of token IDs that the model understands, and `decode` the token IDs the model outputs into human readable text. Each model has a "vocabulary" which is a set of tokens that the model knows, and each token in the vocabulary has an ID corresponding to its position in the vocabulary.

The simplest form of tokenizer might split text on spaces into individual words, and map each of those words to a token ID. E.g.

```
Input text -> Tokenized text -> Token IDs
"The brown dog playfully chased the swift fox" -> "The", "brown", "dog"... -> 7, 0, 1
```

## Byte Pair Encoding (BPE)

Byte pair encoding (BPE) is a more sophisticated tokenization scheme which also supports encoding of unknown words (with additional benefits listed [here](https://github.com/openai/tiktoken#what-is-bpe-anyway)). In the simple tokenization scheme above, if some word does not exist in the vocab, then it will get an `unknown` token, whereas BPE can handle this by breaking unknown words down into subwords, individual characters or even raw bytes. This handling of unknown tokens means that the tokenizer can encode any text, even if it didn't appear in the training data.

In this post we'll write the simplest correct (naive) BPE tokenizer in Zig (0.16).

## Sketching the tokenizer

Printing the tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf file [again]({{< ref "zig-2.md" >}}), we can see some of the important `tokenizer.*` parameters in the metadata:

```
tokenizer.ggml.model: "llama"
tokenizer.ggml.merges: array[61249] = ["▁ t", "e r", "i n", "▁ a", "e n", "o n", "▁t h", "▁ th", ...]
tokenizer.ggml.tokens: array[32000] = ["<unk>", "<s>", "</s>", "<0x00>", "<0x01>", "<0x02>", "<0x03>", "<0x04>", ...]
tokenizer.ggml.token_type: array[32000] = [2, 3, 3, 6, 6, 6, 6, 6, ...]
tokenizer.ggml.bos_token_id: 1
tokenizer.ggml.eos_token_id: 2
```

- `model` is the name of the tokenizer model.
- `tokens` is a list of tokens indexed by the token ID used by the model.
- `token_type` is the type of each token in `tokens` (1=normal, 2=unknown, 3=control, 4=user defined, 5=unused, 6=byte).
- `merges` is the list of rules for joining two adjacent pieces into one, in priority order.
- `bos_token_id` is a special beginning of sequence marker token.
- `eos_token_id` is a special end of sequence marker token.

More of these are explained [here](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md#ggml).

We can load these fields into a `Tokenizer` struct:

```zig
pub const TokenType = enum(i32) {
  undefined = 0,
  normal = 1,
  unknown = 2,
  control = 3,
  user_defined = 4,
  unused = 5,
  byte = 6,
  _,
};

pub const Tokenizer = struct {
  model: []const u8,
  tokens: []const []const u8, // [] const [] const u8 is a list of strings
  token_type: []const TokenType,
  merges: []const []const u8,
  bos_token_id: u32,
  eos_token_id: u32,
  unknown_token_id: u32,
  vocab: std.StringHashMap(u32), // to hold the token:id mapping
  merge_rank: std.StringHashMap(u32), // to hold the merge:rank mapping

  pub fn init(
    allocator: std.mem.Allocator,
    model: []const u8,
    tokens: []const []const u8,
    token_type: []const TokenType,
    merges: []const []const u8,
    bos_token_id: u32,
    eos_token_id: u32,
    unknown_token_id: u32,
  ) !Tokenizer {
    var vocab = std.StringHashMap(u32).init(allocator);
    errdefer vocab.deinit();
    try vocab.ensureTotalCapacity(@intCast(tokens.len));
    for (tokens, 0..) |token, i| vocab.putAssumeCapacity(token, @intCast(i));

    var merge_rank = std.StringHashMap(u32).init(allocator);
    errdefer merge_rank.deinit();
    try merge_rank.ensureTotalCapacity(@intCast(merges.len));
    for (merges, 0..) |merge, i| merge_rank.putAssumeCapacity(merge, @intCast(i));

    return .{
      .model = model,
      .tokens = tokens,
      .token_type = token_type,
      .merges = merges,
      .bos_token_id = bos_token_id,
      .eos_token_id = eos_token_id,
      .unknown_token_id = unknown_token_id,
      .vocab = vocab,
      .merge_rank = merge_rank,
    };
  }

  pub fn deinit(self: *Tokenizer, allocator: std.mem.Allocator) void {
    self.vocab.deinit();
    self.merge_rank.deinit();
    allocator.free(self.tokens);
    allocator.free(self.token_type);
    allocator.free(self.merges);
    self.* = undefined;
  }
};
```

The strings themselves still belong to the GGUF metadata, and `deinit` only frees the arrays and maps, so the tokenizer must not outlive the metadata.

We also need to extend the gguf parser to initialize the tokenizer:

```zig
fn loadTokenizer(metadata: std.StringHashMap(GgufMetadataKvT), allocator: std.mem.Allocator) !tokenizer_mod.Tokenizer {
  const tokens_arr = metadata.get("tokenizer.ggml.tokens").?.value.GGUF_METADATA_VALUE_TYPE_ARRAY;
  const tokens = try allocator.alloc([]const u8, tokens_arr.array.len);
  errdefer allocator.free(tokens);
  for (tokens_arr.array, tokens) |item, *dst| {
    dst.* = item.GGUF_METADATA_VALUE_TYPE_STRING.data;
  }

  const token_type_arr = metadata.get("tokenizer.ggml.token_type").?.value.GGUF_METADATA_VALUE_TYPE_ARRAY;
  const token_type = try allocator.alloc(tokenizer_mod.TokenType, token_type_arr.array.len);
  errdefer allocator.free(token_type);
  for (token_type_arr.array, token_type) |item, *dst| {
    dst.* = @enumFromInt(item.GGUF_METADATA_VALUE_TYPE_INT32);
  }

  const merges_arr = metadata.get("tokenizer.ggml.merges").?.value.GGUF_METADATA_VALUE_TYPE_ARRAY;
  const merges = try allocator.alloc([]const u8, merges_arr.array.len);
  errdefer allocator.free(merges);
  for (merges_arr.array, merges) |item, *dst| {
    dst.* = item.GGUF_METADATA_VALUE_TYPE_STRING.data;
  }

  return tokenizer_mod.Tokenizer.init(
    allocator,
    metadata.get("tokenizer.ggml.model").?.value.GGUF_METADATA_VALUE_TYPE_STRING.data,
    tokens,
    token_type,
    merges,
    metadata.get("tokenizer.ggml.bos_token_id").?.value.GGUF_METADATA_VALUE_TYPE_UINT32,
    metadata.get("tokenizer.ggml.eos_token_id").?.value.GGUF_METADATA_VALUE_TYPE_UINT32,
    metadata.get("tokenizer.ggml.unknown_token_id").?.value.GGUF_METADATA_VALUE_TYPE_UINT32,
  );
}
```

## BPE Tokenizer Algorithm

Our new tokenizer has two goals:
- encode: map an input string to the tokens specified in `tokens`, outputting an array of IDs.
- decode: look up each ID the LLM outputs in `tokens` and join the strings to create readable text.

Note that it is not the responsibility of the tokenizer to create token embeddings, which will be done by the model at the first step of inference.

The first operation of the tokenizer is to split the text into single characters (Unicode codepoints), replace each space with `▁` and add a `▁` at the start. E.g. the text `the` becomes `▁ t h e`.

The next operation is to iterate over the characters and find the highest priority adjacent pair, by looking up each pair of characters in `merge_rank`, and merging the pair with the highest rank. A pair's rank is its index in `merges`, so a lower number means a higher rank.

For example, given our sampled merges array contains: `["▁ t", "e r", "i n", "▁ a", "e n", "o n", "▁t h", "▁ th", ...]`, say our input string was `therein`, which becomes `▁ t h e r e i n` after step one.

We iterate over pairs of characters and look up each pair's rank e.g. `▁ t = 0` has the highest rank, so this is merged first:

```
rule "▁ t" -> ▁t h e r e i n
```

We then iterate over the pairs again: `▁t h`, `h e`, `e r`, `r e`, `e i`, `i n`. `e r` (rank 1) now has the highest rank, so this is merged next, then `i n` (rank 2), then `▁t h` (rank 6):

```
rule "e r"  -> ▁t h er e i n
rule "i n"  -> ▁t h er e in
rule "▁t h" -> ▁th er e in
```

This continues until no more pairs can be merged. Using just these sample merges, we end up with the pieces: `▁th er e in`.

Finally we look up each of the pieces in `tokens` to get its ID. If there is no ID, then we fall back to raw bytes. Llama uses SentencePiece Model (SPM) byte fallback tokens (defined [here](https://github.com/google/sentencepiece/blob/a8b911c4f9fc2fc4e6b6e0d6ff83132ca24c9f22/src/model_interface.cc#L272-L281)) which are of the format `<0xXX>` i.e. two uppercase hex digits `XX`.

Note that we don't add `eos_token_id` to the end of the output array, because we want to prompt the model to continue the text. The model outputs it once it has finished generating an answer.

For `decode`, each ID in the array is looked up in `tokens`, and the strings are concatenated, with a few clean-up steps:
- skip control and unknown tokens (`<s>`, `</s>`, `<unk>`)
- convert `<0xXX>` tokens back into their raw bytes
- replace each `▁` with a space, and drop the leading space

Note that this assumes `decode` is given the complete sequence and doesn't handle streaming. 

## BPE Tokenizer Naive Implementation

Let's start by defining the interfaces on our tokenizer:

```zig
pub const Tokenizer = struct {
  pub fn encode(self: *const Tokenizer, allocator: std.mem.Allocator, text: []const u8) ![]u32 {
    _ = self;
    _ = allocator;
    _ = text;
    return error.Unimplemented;
  }

  pub fn decode(self: *const Tokenizer, allocator: std.mem.Allocator, ids: []const u32) ![]u8 {
    _ = self;
    _ = allocator;
    _ = ids;
    return error.Unimplemented;
  }
};
```

For decode, the implementation is simpler, so let's start there:

```zig
pub fn decode(self: *const Tokenizer, allocator: std.mem.Allocator, ids: []const u32) ![]u8 {
  var out: std.ArrayList(u8) = .empty;
  defer out.deinit(allocator);

  for (ids) |id| {
    const token = self.tokens[id];
    switch (self.token_type[id]) {
      .control, .unknown => continue,
      .byte => try out.append(allocator, std.fmt.parseInt(u8, token[3..5], 16) catch unreachable),
      else => try out.appendSlice(allocator, token),
    }
  }

  const text = std.mem.cutPrefix(u8, out.items, "▁") orelse out.items;
  return std.mem.replaceOwned(u8, allocator, text, "▁", " ");
}
```

And here's a quick test to show how it works:

```zig
test "decode" {
  const allocator = std.testing.allocator;
  const tokens = try allocator.dupe([]const u8, &.{ "<unk>", "<s>", "</s>", "▁hello", "▁world", "!" });
  const token_type = try allocator.dupe(TokenType, &.{ .unknown, .control, .control, .normal, .normal, .normal });
  const merges = try allocator.dupe([]const u8, &.{});
  var tokenizer = try Tokenizer.init(allocator, "llama", tokens, token_type, merges, 1, 2, 0);
  defer tokenizer.deinit(allocator);

  // <s> ▁hello <unk> ▁world ! </s>
  const text = try tokenizer.decode(allocator, &.{ 1, 3, 0, 4, 5, 2 });
  defer allocator.free(text);
  try std.testing.expectEqualStrings("hello world!", text);
}
```

For `encode`, the basic outline is:
```zig
pub fn encode(self: *const Tokenizer, allocator: std.mem.Allocator, text: []const u8) ![]u32 {
  // 1. replace all " " with "▁" and prepend "▁" to the start of the text

  // 2. convert text to unicode codepoints

  // 3. iterate over pairs of codepoints
  // and repeatedly merge the highest-ranked adjacent pairs
  // until no more pairs can be merged

  // 4. look up each token to get the token ID, falling back to
  // raw bytes if the token is not in the vocab.
}
```

To start with we replace all " " and use Zig's [`std.unicode.Utf8View`](https://ziglang.org/documentation/0.16.0/std/#std.unicode.Utf8View) to convert the bytes to unicode codepoints:

```zig
// 1. replace all " " with "▁"
const replaced = try std.mem.replaceOwned(u8, allocator, text, " ", "▁");
defer allocator.free(replaced);

// prepend "▁" to the start of the text
const s = try std.mem.concat(allocator, u8, &.{ "▁", replaced });
defer allocator.free(s);

// 2. convert text to unicode codepoints
var pieces: std.ArrayList([]const u8) = .empty;
defer pieces.deinit(allocator);
var view = try std.unicode.Utf8View.init(s);
var it = view.iterator();
while (it.nextCodepointSlice()) |cp| {
  try pieces.append(allocator, cp);
}
```

Next we repeatedly iterate over the codepoints and find the next highest ranked adjacent pair:

```zig
while (true) {
  var best: ?struct { i: usize, rank: u32 } = null;
  if (pieces.items.len < 2) break;
  for (0..pieces.items.len - 1) |i| {
    const left = pieces.items[i];
    const right = pieces.items[i + 1];
    const key = try std.mem.concat(allocator, u8, &.{ left, " ", right });
    defer allocator.free(key);
    if (self.merge_rank.get(key)) |rank| {
      if (best == null or rank < best.?.rank) {
        best = .{ .i = i, .rank = rank };
      }
    }
  }
  if (best == null) break; // no more pairs can be merged
```

On each iteration, we merge the highest ranked pair. Each element of the `pieces` array is a slice over one codepoint, e.g. `▁ t h e` is represented as:

```
bytes:  [ E2 | 96 | 81 | t  | h  | e  ]
index:    0    1    2    3    4    5

pieces: [0] ptr=0 len=3  "▁"
        [1] ptr=3 len=1  "t"
        [2] ptr=4 len=1  "h"
        [3] ptr=5 len=1  "e"
```

In order to merge pieces without any additional allocation, we can widen the left slice to cover the right one, e.g. merging "▁ t", piece 0 keeps its pointer, and its length grows by piece 1's length:

```
bytes:  [ E2 | 96 | 81 | t  | h  | e  ]
index:    0    1    2    3    4    5

pieces: [0] ptr=0 len=4  "▁t"   <- widened to cover bytes 0 to 3
        [1] ptr=3 len=1  "t"    <- now also covered by piece 0
        [2] ptr=4 len=1  "h"
        [3] ptr=5 len=1  "e"
```

We then remove piece 1 ("t") from the array as it is now part of piece 0's slice, and the remaining pieces shift left by 1 element:

```
pieces: [0] ptr=0 len=4  "▁t"
        [1] ptr=4 len=1  "h"    <- was [2]
        [2] ptr=5 len=1  "e"    <- was [3]
```

The bytes themselves never move, only the list of slices gets shorter.

This is implemented as:

```zig
  const best_i = best.?.i;
  const left = pieces.items[best_i];
  const right = pieces.items[best_i + 1];
  pieces.items[best_i] = left.ptr[0 .. left.len + right.len];
  _ = pieces.orderedRemove(best_i + 1); // delete index and shift left
} // end while loop
```

Finally we look up each piece in the vocab to find the token ID, falling back to SPM byte fallback tokens if the token isn't in the vocab:

```zig
var ids: std.ArrayList(u32) = .empty;
errdefer ids.deinit(allocator);
try ids.append(allocator, self.bos_token_id);
for (pieces.items) |piece| {
  if (self.vocab.get(piece)) |id| {
    try ids.append(allocator, id);
  } else {
    // fall back to raw bytes if piece not found in vocab.
    // llama uses SPM (SentencePiece Model) byte fallback tokens
    // https://github.com/google/sentencepiece/blob/a8b911c4f9fc2fc4e6b6e0d6ff83132ca24c9f22/src/model_interface.cc#L272-L281
    for (piece) |byte| {
      var buf: [6]u8 = undefined;
      const key = std.fmt.bufPrint(&buf, "<0x{X:0>2}>", .{byte}) catch unreachable;
      try ids.append(allocator, self.vocab.get(key) orelse self.unknown_token_id);
    }
  }
}
```

The full encode function:

```zig
pub fn encode(self: *const Tokenizer, allocator: std.mem.Allocator, text: []const u8) ![]u32 {
  // 1. replace all " " with "▁" and prepend "▁" to the start of the text
  const replaced = try std.mem.replaceOwned(u8, allocator, text, " ", "▁");
  defer allocator.free(replaced);
  const s = try std.mem.concat(allocator, u8, &.{ "▁", replaced });
  defer allocator.free(s);

  // 2. convert text to unicode codepoints
  var pieces: std.ArrayList([]const u8) = .empty;
  defer pieces.deinit(allocator);
  var view = try std.unicode.Utf8View.init(s);
  var it = view.iterator();
  while (it.nextCodepointSlice()) |cp| {
    try pieces.append(allocator, cp);
  }

  // 3. iterate over pairs of codepoints
  // and repeatedly merge the highest-ranked adjacent pairs
  // until no more pairs can be merged
  while (true) {
    var best: ?struct { i: usize, rank: u32 } = null;
    if (pieces.items.len < 2) break;
    for (0..pieces.items.len - 1) |i| {
      const left = pieces.items[i];
      const right = pieces.items[i + 1];
      const key = try std.mem.concat(allocator, u8, &.{ left, " ", right });
      defer allocator.free(key);
      if (self.merge_rank.get(key)) |rank| {
        if (best == null or rank < best.?.rank) {
          best = .{ .i = i, .rank = rank };
        }
      }
    }
    if (best == null) break; // no more pairs can be merged

    // merge: widen the left slice over the right (they're contiguous in `s`),
    // so this needs no allocation
    const best_i = best.?.i;
    const left = pieces.items[best_i];
    const right = pieces.items[best_i + 1];
    pieces.items[best_i] = left.ptr[0 .. left.len + right.len];
    _ = pieces.orderedRemove(best_i + 1); // delete index and shift left
  }

  // 4. look up each token to get the token ID, falling back to
  // raw bytes if the token is not in the vocab
  var ids: std.ArrayList(u32) = .empty;
  errdefer ids.deinit(allocator);
  try ids.append(allocator, self.bos_token_id);
  for (pieces.items) |piece| {
    if (self.vocab.get(piece)) |id| {
      try ids.append(allocator, id);
    } else {
      // fall back to raw bytes if piece not found in vocab.
      // llama uses SPM (SentencePiece Model) byte fallback tokens
      // https://github.com/google/sentencepiece/blob/a8b911c4f9fc2fc4e6b6e0d6ff83132ca24c9f22/src/model_interface.cc#L272-L281
      for (piece) |byte| {
        var buf: [6]u8 = undefined;
        const key = std.fmt.bufPrint(&buf, "<0x{X:0>2}>", .{byte}) catch unreachable;
        try ids.append(allocator, self.vocab.get(key) orelse self.unknown_token_id);
      }
    }
  }
  return ids.toOwnedSlice(allocator);
}
```

And a couple of tests: one showing the token IDs `encode` produces, including the byte fallback, and one checking that `decode(encode(text))` gives back the original text:

```zig
fn testTokenizer(allocator: std.mem.Allocator) !Tokenizer {
  const tokens = try allocator.dupe([]const u8, &.{ "<unk>", "<s>", "</s>", "<0xC3>", "<0xA9>", "▁", "t", "h", "e", "▁t", "▁th", "▁the" });
  const token_type = try allocator.dupe(TokenType, &.{ .unknown, .control, .control, .byte, .byte, .normal, .normal, .normal, .normal, .normal, .normal, .normal });
  const merges = try allocator.dupe([]const u8, &.{ "▁ t", "▁t h", "▁th e" });
  return Tokenizer.init(allocator, "llama", tokens, token_type, merges, 1, 2, 0);
}

test "encode" {
  const allocator = std.testing.allocator;
  var tokenizer = try testTokenizer(allocator);
  defer tokenizer.deinit(allocator);

  // "the the" -> <s> ▁the ▁the
  const ids = try tokenizer.encode(allocator, "the the");
  defer allocator.free(ids);
  try std.testing.expectEqualSlices(u32, &.{ 1, 11, 11 }, ids);

  // "é" isn't in the vocab, so it falls back to its UTF-8 bytes -> <s> ▁ <0xC3> <0xA9>
  const fallback = try tokenizer.encode(allocator, "é");
  defer allocator.free(fallback);
  try std.testing.expectEqualSlices(u32, &.{ 1, 5, 3, 4 }, fallback);
}

test "round trip" {
  const allocator = std.testing.allocator;
  var tokenizer = try testTokenizer(allocator);
  defer tokenizer.deinit(allocator);

  for ([_][]const u8{ "the the", "é", "the é" }) |input| {
    const ids = try tokenizer.encode(allocator, input);
    defer allocator.free(ids);
    const text = try tokenizer.decode(allocator, ids);
    defer allocator.free(text);
    try std.testing.expectEqualStrings(input, text);
  }
}
```

## Comparing with llama.cpp

To check our tokenizer against a real implementation, we can run llama.cpp's `llama-tokenize` tool on the same GGUF file:

```
$ llama-tokenize -m tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf -p "the therein" --log-disable
     1 -> '<s>'
   278 -> ' the'
   727 -> ' there'
   262 -> 'in'
```

Our `encode` produces the same IDs:

```
encode("the therein") = { 1, 278, 727, 262 }
```

# Optimizations in a real BPE implementation

The naive implementation presented here is O(n²) because of the repeated loop over every pair with each merge. We also shift the array with `orderedRemove` which is expensive.

Real implementations, such as Hugging Face's Rust [`tokenizers`](https://github.com/huggingface/tokenizers) library, make a few optimizations:
- Pieces are kept in a linked list instead of an array, so removing a piece is just changing the pointer of a node instead of shifting the whole array.
- A priority queue avoids iterating over the full array of pieces each time.
- Fewer allocations: instead of building a `"left right"` string for every pair, the Hugging Face implementation looks up the pair of token IDs directly to get its merge rank and resulting token.

Interestingly, Hugging Face still uses a naive approach like ours for short words ([`merge_multipass.rs`](https://github.com/huggingface/tokenizers/blob/0b753d0887da6e0f58162a80fe0246582856a3c1/tokenizers/tk-encode/src/models/bpe/merge_multipass.rs)), because it's faster there. Longer words use the priority queue, which is O(n log n).

Next up: a transformer forward pass on the CPU.
