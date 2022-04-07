_As the project grows, new variables are written but with the time are forgotten ( hidden )_

_On this page, we will update and save this all known variable that any user could add to his configuration.php on_ `/videos` _in case does not have them._

**NOTE :**

0 = Disable , False

1= Enable , True

`$global['disableImportVideo'] = 1;` _// This will hide the import video tab_

`$global['concurrent'] = {concurrent encoding process};` _// Default is 1, but you can have more encoding process at the same time increasing the value of this variable_

`$global['php'] = '/usr/bin/php';` _// Location of the PHP executable_

`$global['ffmpeg'] = '/usr/bin/ffmpeg';` _// Location of the FFMPEG executable_

`$global['youtube-dl'] = '/usr/local/bin/youtube-dl';` _// Location of the youtube-dl executable_

> For example, for youtube-dl you can use proxychains so it will be  `$global['youtube-dl'] = 'proxychains youtube-dl';`


`$global['byPassVideoFileHasErrors'] = 1;` _// Will not check the encoded file for errors [Issue#433](https://github.com/WWBN/AVideo-Encoder/issues/433)_

