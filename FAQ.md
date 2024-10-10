### Can I use a different IDE?

You can add a new IDE by custom configuration [here](https://github.com/onlook-dev/onlook/blob/0d32a79645ea1b7adf7ab4b7ff5e61a382aadc3d/app/common/ide.ts). See command usage [here.](https://github.com/onlook-dev/onlook/blob/0d32a79645ea1b7adf7ab4b7ff5e61a382aadc3d/app/electron/main/code/index.ts#L71-L91)

Otherwise, [open an issue](https://github.com/onlook-dev/onlook/issues/new/choose) with us!

### Can I use Onlook without signing in?
Yes, you can run Onlook from source by following the instructions [here](https://github.com/onlook-dev/onlook?tab=readme-ov-file#installation).

If you'd like a production-level build instead of running from the command line, you can run 
`npm run build` and `npm run package` in the `app` folder. Afterwhich you'll have a build you can use in `app/release/some-version-number`. 

You can then use the .DMG file generated from that step to install Onlook to your machine. 
