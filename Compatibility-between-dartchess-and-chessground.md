Both libraries share same names, like `Side`.

To avoid conflicts, always use `dartchess` model classes.

Use chessground compatibility extensions to simplify mapping from dartchess to chessground.

Example:

```dart
import 'package:dartchess/dartchess.dart';
import 'package:chessground/chessground.dart' as cg;
import 'package:lichess_mobile/src/utils/chessground_compat.dart';

final Side orientation = Side.white;

final boardData = cg.BoardData(
  interactableSide: cg.InteractableSide.none,
  orientation: orientation.cg, // use the `.cg` getter from chessground_compat
  fen: kInitialBoardFEN,
);
```