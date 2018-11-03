## Functionality

The `k.image` commands allows for user interaction with the Gelbooru API to output Touhou image URLs (plus source, if it exists) to Discord channels.

The alternative, `k.nsfwimage` is very much identical to `k.image`, except the `k.image` command restricts results to Gelbooru's `safe` rating, meanwhile `k.nsfwimage` restricts results to the `explicit` rating.

Because of it's inherent NSFW nature, the `k.nsfwimage` variant of the command can only be executed within a **Channel marked as NSFW** or a **Private Direct Message Channel**. This command will return an error message should it be executed in a public channel marked as non-NSFW, which it will be by default.

## Basic Usage

Random images can be queried with the raw use of the `k.image` command. This will take a random Gelbooru image tagged `touhou` and `rating:safe`, and return the Image URL (plus source, if it exists) to the same Discord channel it was requested in.

The same usage as above applies to the `k.nsfwimage` command, except this image will be marked with `touhou` and `rating:explicit`.

## Intermediate Usage

Custom tags can also be requested with the use of additional command parameters. Executing the command `k.image beach` will include the tag `beach` along with the default tags of `touhou` and `rating:safe` to the overall query, and return a random image that fits all the tagged criteria.

Tags can be excluded from queries by adding a 'minus' to the start of the tag. For example, if the user wants an image of Cirno without any Frogs, the following command would work: `k.image cirno -frog`.

Touhou Characters can also be requested as custom tags. Name lookup routines are implemented to help match a partial name given as a parameter with the full 'Gelbooru-tag Friendly' name. For example, searching `k.image reimu` will lookup the name `reimu` within a list of all character names, which will then output the full name of `Reimu Hakurei`. However, this still isn't 'Gelbooru-tag Friendly'. A variety of additional tests are then ran on the name to ensure its validity, such as:

* Swapping the First and Last name (Common in Japan. Not all characters need this however. See Alice Margatroid)
* Adding `_(touhou)` to the end (See Junko)

In the case of the above name `Reimu Hakurei`, a test is run on the name as a whole against the API which concludes that this is the incorrect tag, indicated by the lack of results. The routine then swaps the first and last names before testing again, where it will then find `Hakurei Reimu` is in fact the correct tag. Should this fail, `_(touhou)` is also appended onto the end of the string, as some characters (see Junko) require this in order to become a valid tag.

Once the routine tests one of these alternatives against the API and concludes this is the valid name from the amount of results it gets, it will then continue to lookup any other names given, and finally post the final image URL (plus source, if it exists) with the user's requested character Custom tags.

For getting images of one and only one specific character, the additional tag `solo` also works quite nicely in ensuring only an image URL containing just this character is returned. An example command for Reimu would look something like `k.image reimu solo`. Otherwise, any image containing Reimu is returned, which may not be desired, potentially returning an image where Reimu is only a tiny speck among an image where every single other Touhou character is featured.

The same usage as above applies to the `k.nsfwimage` command, except this image will be marked with the `rating:explicit` tag instead of the `rating:safe` tag.

## Advanced Usage

Name lookups can be manually escaped by the use of a custom prefix and suffix extension on the tag. Adding `$` characters to the end and beginning of a tag tells the routine not to interpret the tag as a potential character, preventing errors where some characters could have a common word within their name. These symbols are stripped before the tag is used. For example, if you wanted to literally search for `reimu` instead of her full name of `Hakurei Reimu` (which, mind you, is pointless due to the latter being the correct tag), you can indicate this to the routine by executing a command that looks like `k.image $reimu$`. This will end up searching for an image containing tags `touhou`, `rating:safe` and `reimu`.

These 'escaped' names also work flawlessly in unison with un-escaped names and ordinary tags in the same command.