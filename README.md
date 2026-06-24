# Azu

**Azu** ("**A**lternative **S**ubstitute **U**ser", with Z instead of S for the coolness factor) is a new take on `setuid` programs. Instead of requiring your password, it authenticates using `ssh-agent`. This allows for a hassle-free authentication experience.

## Free Range, Organic Software

**Azu** was written without any help from AI *whatsoever*.

## Use-cases

Azu was created because I hate having to type my password constantly. That's it.

## Installation

### With [`just`](https://just.systems)

Just is required because Azu is a `setuid` program.

```sh
just install
azu --setup
```

### Manually

TODO: Write this section

## Crates

- `azu`: The root workspace package. Provides both a binary and a library
- [`azuedit`](./azuedit/): Tool for securely editing files with elevated privileges. Comparable to [`sudoedit`](https://man.archlinux.org/man/sudo.8.en#e)
- [`azu-sudo-shim`](./azu-sudo-shim): A best-effort, mostly drop-in `sudo` binary that translates *most* (but not all) `sudo`-style arguments to `azu`-style ones. Thin wrapper around `azu`.
- [`azunyan`](./azunyan): pwints azunyan fanawt in youw tewminaw (has n-nyothing t-to do with woot b-but azusa is k-kawaii~) ([K-ON! wefewence XD](https://antifandom.com/k-on/wiki/Azusa_Nakano))

## Roadmap

- [ ] Implement literally everything

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md)

## Security Policy

See [`SECURITY.md`](./SECURITY.md).

## Random resources (not referenced in any way)

- [YouTube – Kasane Teto - Teto territory](https://www.youtube.com/watch?v=JALbemLw3G4) (teto > miku)
- [YouTube – Nyan cat nyaning original song](https://www.youtube.com/watch?v=T96yuWBG1Aw)
- [YouTube – \[Hatsune Miku Anime PV\] Viva Happy feat. 初音ミク / Mitchie M](https://www.youtube.com/watch?v=WiUjG9fF3zw) (the first vocaloid song I ever listened to desu)
- [Youtube – Azusa turn into Azunyan【K-ON!】](https://www.youtube.com/watch?v=Ttxny7e4obM)
- [Youtube – RETAKE: 【紙ミク】ねこみみスイッチ【踊ってみた】](https://www.youtube.com/watch?v=kt-lnIcE19k)
- [Youtube – Rainbow JakkaJan](https://www.youtube.com/watch?v=uzmt5Dju67w)
- [GitHub – uwuify](https://github.com/Daniel-Liu-c0deb0t/uwu) (used for uwu text with some minor modifications)
- [pixiv – ＃あずにゃん](https://www.pixiv.net/en/tags/あずにゃん/artworks) (azunyan awtwowk if you'we too wazy t-to instaww the a-azunyan binawy)

## Licence

[European Union Public License 1.2](./LICENCE.txt)
