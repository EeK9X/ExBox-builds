# ExBox (Rust preview)

An unfinished preview of [ExBox](https://github.com/EeK9X/ExBox-builds), rewritten in Rust. ExBox lists the Xbox PC games installed on your PC and starts them, with looks modeled on the Xbox dashboards. The preview does what 0.11.1 does. It has passed automated tests, but nobody has used it on a real PC yet.

**[Download the zip](https://github.com/EeK9X/ExBox-builds/raw/rust-builds/ExBox-Rust-0.11.1-rust.1-portable.zip)**, unzip it into a folder of its own and start `ExBox-Rust.exe`.

It runs next to the normal ExBox with its own settings, and neither one updates to the other. Imported files and the Xbox sign-in don't come along.

**First run on Windows:** the app isn't code-signed yet. If you see "Windows protected your PC", click "More info", then "Run anyway". Smart App Control blocks it while it is on.

**To remove it:** choose "Uninstall..." in its Settings. The normal ExBox stays as it is.

The normal version is on the [main branch](https://github.com/EeK9X/ExBox-builds). [Source code](https://github.com/EeK9X/ExBox-builds/raw/rust-builds/ExBox-Rust-0.11.1-rust.1-source.zip) (GPL-3.0 or later). Not made by or affiliated with Microsoft.
