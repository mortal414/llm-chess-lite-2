# Prompt graph

[Run the playground](../README.md)

The default configuration uses GPT-5.6 Luna, low reasoning effort, and 2,048 total output tokens. Change these in Configuration.

The saved graph is snapshotted when a game starts. Configuration edits affect the next game after saving. Existing saved custom graphs are preserved: click **New** in Configuration to create a system using the new strict graph.

Template variables include `{fen}`, `{sideToMove}`, `{legalMovesText}`, `{sanHistory}`, `{uciHistory}`, `{moveNumber}`, `{lastMove}`, `{candidateMove}`, and `{node.parse_move.output.move}`.

Explicit `firstLegalMove` nodes remain available for custom playground graphs and are labeled as fallbacks in the returned trace. They are absent from the default and must never be scored as a model's chess move. The parser now distinguishes long and short castling and rejects commentary containing several candidate moves.

## Related experiment

The [saved companion experiment](https://github.com/mortal414/llmchess/tree/main/docs/episode-02) compares the models configured at the time on small endgames and records complete games. Its `episode-02` folder name comes from the GPT Learning video idea, which did not become an ongoing series. This UI is for interactive exploration, not the source of those experiment scores.
