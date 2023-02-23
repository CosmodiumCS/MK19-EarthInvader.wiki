# Welcome to the Earth-Invader wiki!

Earth Invader (EI) is a multi functional discord bot, similar to Cyberchef. It uses discord as the interface, and has various ciphers originating from the [Skeleton Key Project](https://github.com/CosmodiumCS/SkeletonKey).

## How to Use
Earth Invader (EI) is very simple to use, and the basic syntax looks like this:
```
/b64 e your encoded text
```
- `/b64` is your chosen cipher
- `e` is your chosen action of "encode"
- anything after that will be encoded. So if you were to input `your encoded text`, it would be output as `eW91ciBlbmNvZGVkIHRleHQ=`. 

Similarly, we can decode the thing you just encoded! This syntax looks like this:
```
/b64 d eW91ciBlbmNvZGVkIHRleHQ=
```
- `/b64` is the cipher being used
- `d` is the "decode" action
- `eW91ciBlbmNvZGVkIHRleHQ=` is the text to be decoded.
> Keep in mind that the `=` at the end of the base64 encoded string is required.
