# Welcome to the Earth-Invader wiki!

Earth Invader (EI) is a multi functional discord bot, similar to Cyberchef. It uses discord as the interface, and has various ciphers originating from the [Skeleton Key Project](https://github.com/CosmodiumCS/SkeletonKey).

## Encoding
Earth Invader (EI) is very simple to use, and the basic syntax looks like this:
```
/b64 e your encoded text
```
![image](https://user-images.githubusercontent.com/83854400/220992621-e3324a2e-2e8c-4860-9f45-c3510c120c6b.png)

- `/b64` is your chosen cipher
- `e` is your chosen action of "encode"
- anything after that will be encoded. So if you were to input `your encoded text`, it would be output as `eW91ciBlbmNvZGVkIHRleHQ=`. 

![image](https://user-images.githubusercontent.com/83854400/220992719-ab748db6-7f1e-4f0e-84b3-4a98c4c868e1.png)

### Decoding

Similarly, we can decode the thing you just encoded! This syntax looks like this:
```
/b64 d eW91ciBlbmNvZGVkIHRleHQ=
```
![image](https://user-images.githubusercontent.com/83854400/220992814-5120241d-9d7a-488e-be74-34bfbc15d52f.png)

- `/b64` is the cipher being used
- `d` is the "decode" action
- `eW91ciBlbmNvZGVkIHRleHQ=` is the text to be decoded.
> Keep in mind that the `=` at the end of the base64 encoded string is required.

![image](https://user-images.githubusercontent.com/83854400/220992876-8825a8a7-23cd-4ae6-bc63-837b485fcb0f.png)

### Using Keys

Some ciphers require keys to be used, such as the Caesar Cipher. In this case, the key is a given integer. The syntax is basically the same, but with an added parameter of a number:

```
/cc e 69 text to be encoded
```

![image](https://user-images.githubusercontent.com/83854400/220993787-d6f0a9bc-9aa0-452e-9e1d-7077607401ad.png)

- `69` is the numerical key that is required for the Caesar Cipher to operate. This does not always have to be a number, the type of key can depend on the cipher.

![image](https://user-images.githubusercontent.com/83854400/220994497-d1302fe8-b9bd-42af-a067-c005de2f5648.png)

And just like base64, we decode it the same way, using the key.

```
/cc d 69 kvok kf sv vetfuvu
```
![image](https://user-images.githubusercontent.com/83854400/220994859-92aafc67-8487-4149-80e7-f0b64de8165a.png)
![image](https://user-images.githubusercontent.com/83854400/220994967-c7c8694b-8443-4c50-a235-c599cdda4d47.png)

Keep in mind, that if we provided the **wrong** key, the cipher will return something different, as the right key is required to decode the cipher:

![image](https://user-images.githubusercontent.com/83854400/220995351-47586ea1-802d-46da-b176-5c793d6f698a.png)
![image](https://user-images.githubusercontent.com/83854400/220995249-0606b2ff-38cf-4d97-b05f-d11043dbcb6d.png)


