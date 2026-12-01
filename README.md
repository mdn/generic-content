# MDN Generic Content

Various pieces of content, mostly formerly living in the `yari/copy` directory.

## Getting Started

To get up and running, first ensure you've set up [`rari`](https://github.com/mdn/rari), then follow these steps:

```sh
# clone the repo
git clone git@github.com:mdn/generic-content.git
# set up the correct path to the files
cd rari
export GENERIC_CONTENT_ROOT=../generic-content/files
```

## Profile images

Photos on the [About](files/about/about.md) page are hosted in the bucket serving `https://mdn.dev/generic-content/about/profiles/`, not in this repository. Ask a maintainer with bucket access to upload them.

- Format: progressive JPEG, sRGB, quality 50 (about 10 to 20 KB).
- Dimensions: square, 309x309 px, cropped around the face.
- Name: `<firstname>-309x309@1x.jpg`, lowercase.
- Folder: team members in `profiles/`, Product Advisory Board in `profiles/pab/`, Open Web Docs in `profiles/owd/`.

To convert a photo, either:

- Use [Squoosh](https://squoosh.app): crop square around the face, resize to 309x309, choose MozJPEG, set quality to 50, and keep "Progressive rendering" (under advanced settings) enabled.
- Or run ImageMagick (crops to a centered square, so check the face is not cut off). The input must already be sRGB, otherwise colors may shift. For other color profiles, add `-profile sRGB.icc` before `-strip`:

  ```sh
  magick input.jpg -resize '309x309^' -gravity center -extent 309x309 \
    -colorspace sRGB -strip -interlace JPEG -quality 50 name-309x309@1x.jpg
  ```

Add the image as the list item after the role in the person's `<team-member>` entry in `files/about/about.md`:

```md
- ![Profile picture of Name](https://mdn.dev/generic-content/about/profiles/name-309x309@1x.jpg)
```

## Contributing

Our project welcomes contributions from any member of our community.
To get started contributing, please see our [Contributor Guide](CONTRIBUTING.md).

By participating in and contributing to our projects and discussions, you acknowledge that you have read and agree to our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

This project is licensed under the [LICENSE](LICENSE.md).
