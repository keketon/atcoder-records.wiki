## Welcome to the atcoder-records wiki!

Records study history in atcode with Rust!!

### Order in Tuple

When I create BinaryHeap containing tuple, I don't need to implement Ord by myself.
The order of tuple is compared from left element to right one.
This is because of tuple implement Ord trait, not because of BinaryHeap.

https://twitter.com/k_yomo_jp/status/1350381004964335624
https://doc.rust-lang.org/std/primitive.tuple.html

e239522b65a4099a215039d83ce40768509e85e2
