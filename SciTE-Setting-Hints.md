Using fasmg with any editor can be challenging as the syntax is so flexible, and everyone has their preferred way of working. For me, code folding is generally overdone. So, in SciTE the following setting only allow explicit folding:
```asm
fold=1
# no auto folding just explicit
fold.asm.syntax.based=0
fold.asm.comment.explicit=1
fold.asm.comment.multiline=0
fold.asm.explicit.anywhere=1
fold.asm.explicit.start=;{
fold.asm.explicit.end=;}
```
I like to wrap `namespace` sections in explicit fold markers. Extending on this, the box comment feature can be used to create large foldable comment regions. Although not undo-able, it doesn't deviate too far from the block comment/uncomment feature - which can almost reverse the box effect.
```asm
# this works with above to create foldable comment
comment.box.start.asm=;{
comment.box.middle.asm=;
comment.box.end.asm=;}

comment.block.asm=;
comment.block.at.line.start.asm=1
```
