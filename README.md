# Under the Stamp

[Open the interactive reader](https://vltanh.me/under-the-stamp/)

A peeled stamp revealed a tiny handwritten Hungarian message. Select a word to compare the ink on the postcard with its mirror image on the back of the stamp. The reader distinguishes visible letters from proposed readings and includes an English translation.

## Sources

The photograph comes from the [original postcard discussion](https://www.reddit.com/r/mildlyinteresting/comments/1yv1qg8/i_peeled_the_stamp_off_an_old_family_postcard/). The transcription draws on [Hungarian readers’ suggestions](https://www.reddit.com/r/hungary/comments/1yv1yhp/repost_i_peeled_the_stamp_off_an_old_family/). Some readings remain uncertain. The font licenses are in `fonts/`.

## Run locally

From the repository root, run `python3 -m http.server 8000` and open [localhost:8000](http://localhost:8000/). No build step is required.

## Updating the public copy

Edit the readings in `words.js` and the alignment in `register.js`. The public site serves a copy of the reader from [standalone/under-the-stamp](https://github.com/vltanh/vltanh.github.io/tree/main/standalone/under-the-stamp). Copy the reader files and `fonts/` there to publish changes. The two repositories do not sync automatically.
