# Eccentric Star Quilt Block

Live page: https://sssiobhan.github.io/eccentric-star-quilt/

An Eccentric Star quilt block rebuilt in pure CSS — no images.
A 3x3 grid: a rust center square with 8 half-square triangles
around it. Every triangle leans the same way, so the star looks
like it is spinning — that lean is the whole block.

## How to reuse it

Copy the `.block` div and the CSS. All the colors are in the
`:root` block at the top of style.css — change them there and the
whole block follows. The block is a square sized with
`min(92vw, 92vh, 640px)`; change that one line to resize it.
Hover the block and the blue and cream swap.
