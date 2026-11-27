# Changelog

## 0.1.2 (2026-11-27)

- Lead with what matters: realistic voices, voice cloning and voice design, in 80 languages. Dropped the old voice and language counts.

## 0.1.1 (2026-11-27)

- The free plan now gives 3,000 credits to start: the README says so, and the out-of-credits error no longer mentions a monthly reset.

## 0.1.0 (2026-11-03)

First release.

- `LazybirdTextToSpeech` component: text or SSML in, MP3 `ByteStream` out, with voice, locale, speed and more voice settings, set at initialization or per call. Sync and async.
- `list_voices` to search your own voices and the Lazybird library.
- Clear `LazybirdError` messages for an invalid API key, missing credits and other failed requests.
