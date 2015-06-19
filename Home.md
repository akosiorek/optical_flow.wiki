## Class Diagram:
https://drive.draw.io/?#G0Bzm0C5qQGMA1aUxES2ZKMUZBZ0U


## Events data

https://www.dropbox.com/s/k8f3i8wjiknpud0/events_1.tsv?dl=0

https://www.dropbox.com/s/vn0pv2xmhi2v497/events_2.tsv?dl=0

Cleaned event files for square, pushbot, skateboard, and balls
https://www.dropbox.com/sh/07w5pac5zos7b1p/AADRS4jfG9Eyoh3hHHhWlpT9a?dl=0

event file for c++ (or convert it yourself using edvstools!)
[event file in binary format for edvstools](https://www.dropbox.com/s/k6i8z2jkpe1qpvg/events.bin?dl=0)

## jaerviewer visualization of ground truth data

https://www.dropbox.com/sh/gm0wsv6lq7xpqz2/AACcQOBQCd7j-uJs6QDAfSNGa?dl=0


## run exe
without logging to stderr:

`src/optical_flow.bin -f '/home/dadrian/git/optical_flow/data/events.bin?dt=0?\&ts=1000' --logdir ~/tmp`

with logging to stderr:

`src/optical_flow.bin -f '/home/dadrian/git/optical_flow/data/events.bin?dt=0?\&ts=1000' --logdir ~/tmp/ --logtostderr 1`

