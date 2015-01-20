````
#! /bin/bash

for x in {10..29}; do
    ./testweave launch weave$x 01:00:00:$x:00:00
done

for y in 13 16; do
    for x in {20..29}; do
        ./testweave link weave$y weave$x
        ./testweave connect weave$y weave$x
        done
done

for y in 10 12 14 15 21 22 23; do
    for x in {10..19}; do
        ./testweave link weave$y weave$x
        ./testweave connect weave$y weave$x
        done
done
````