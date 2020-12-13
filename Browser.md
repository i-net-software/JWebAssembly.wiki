# Testing in the Browser
Today (2019) the browser does not support the needed WebAssembly features. You can [test the supported features](https://wasm-feature-detect.surma.technology/).

The compiler output of JWebEngine used currently:
* bigint
* mutableGlobals (most important)
* referenceTypes (most important)
* saturatedFloatToInt
* signExtensions

## Testing with Chrome
### Command line
If you want test it with Chrome then you can enable it with some command line switches. You need to terminate all chrome instances before you start it with this flags.

`"...\chrome.exe" --js-flags="--experimental-wasm-reftypes --experimental-wasm-eh"`

### Flags
You can also enable the needed features in your default Chrome with the flags. Open the URL chrome://flags/ in a new tab. Search for `WebAssembly` and then enable `Experimental WebAssembly`.

## Testing with Firefox
For Firefox you need to install the [nightly edition](https://www.mozilla.org/de/firefox/channel/desktop/). This edition installed in its own directory and you can use it parallel with the standard edition.

## Testing with Microsoft Edge
### Command line
If you want test it with Edge then you can enable it with some command line switches. You need to terminate all Edge instances before you start it with this flags.

`"...\msedge.exe" --js-flags="--experimental-wasm-reftypes --experimental-wasm-eh"`

