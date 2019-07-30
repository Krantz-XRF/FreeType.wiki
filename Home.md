# FreeType Wiki

Welcome to the FreeType wiki!

Things here are in progress, but you can get some useful information to get started. You can get a working example [at the end](#example) or [in `app/Main.hs`](https://github.com/Krantz-XRF/FreeType/blob/master/app/Main.hs).

For details, see the [Haddock documentation](index.html).

Some important API are listed as follows:

## Library

Use `withFreeType` to wrap your `main` function:

```haskell
FreeType.Library.withFreeType
    :: (Library -> IO a)    -- the procedure
    -> IO a     -- automatically load and free the library
```

## Font Face

Use `withFace` to load a font face:

```haskell
FreeType.Face.withFace
    :: Library          -- the loaded library
    -> String           -- the file path for the font face
    -> Int              -- the index for the font face
    -> (Face -> IO a)   -- the procedure
    -> IO a             -- automatically load and discard
```

## Character Glyph

Use `withCharGlyph` to load a character glyph:

```haskell
FreeType.Glyph.withCharGlyph
    :: Face             -- the loaded font face
    -> Char             -- the character to load
    -> [LoadFlags]      -- load flags
    -> (Glyph -> IO b)  -- the procedure
    -> IO b             -- automatically load and discard
```

## Character Outlines (as Bezier curves)

APIs in `FreeType.Outline` are useful to handle glyph outlines:

```haskell
FreeType.Outline.printOutlineSVG
    :: String   -- colour string
    -> Handle   -- the file handle to print to
    -> POutline -- the pointer to the outline
    -> IO ()    -- print in SVG format to the file
```

```haskell
FreeType.Outline.extractBezier
    :: Bezier b -- see the following class Bezier
    => POutline -- the pointer to the outline
    -> Int      -- shift
    -> Int      -- delta
    -> IO b     -- the extracted Bezier curves
```

Note: what is `shift` ans `delta`? The coordinates of the Bezier curves are transformed as if passed to ``\x -> x `shiftL` shift - delta``.

Bezier curves should implement `class Bezier`:

```haskell
class Bezier b where
    emptyBezier :: b
    moveTo :: Vector Int -> b -> b
    lineTo :: Vector Int -> b -> b
    conicTo :: Vector Int -> Vector Int -> b -> b
    cubicTo :: Vector Int -> Vector Int -> Vector Int -> b -> b
```

Or, if the Bezier curve is represented as a list of Bezier curve segments, the segment type should implement `class BezierSegment`:

```haskell
class BezierSegment b where
    lineFromTo :: Vector Int -> Vector Int -> b
    conicFromTo :: Vector Int -> Vector Int -> Vector Int -> b
    cubicFromTo :: Vector Int -> Vector Int -> Vector Int -> Vector Int -> b
```

If any type `b` is an instance of `BezierSegment`, `[b]` is automatically implemented as `Bezier` instances. So choose to implement either one is OK.

## Example

An example program to extract outline glyph for character A from the font. This is a simplified version of the bundled executable in this package (in the `app` subdirectory).

```haskell
import System.IO

import FreeType.Library
import FreeType.Face
import FreeType.Glyph
import FreeType.Outline
import FreeType.Types

main :: IO ()
main =
    withFreeType $ \lib ->
    withFace lib "test-font.otf" 0 $ \face -> do
        putStrLn "FreeType: Ready."
        setCharSize face 0 16.0 0 0
        putStrLn "Font face loaded."
        withCharGlyph face 'A' [LoadNoBitmap] $ \g -> do
            putStrLn "Glyph loaded: 'A'."
            og <- castOutlineGlyph g
            withFile "A.svg" $ \outFile -> do
                putStrLn "Outline glyph confirmed."
                let po = c_outline og
                -- Here this transformation is because SVG and FreeType use
                -- different coordinate systems, we should flip the Y axis.
                outlineTransform po (Matrix 1 0 0 (-1))
                printOutlineSVG "black" outFile po
```
