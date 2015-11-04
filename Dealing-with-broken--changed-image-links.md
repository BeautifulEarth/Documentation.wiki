It is possible some images in our system will be taken down on their host sites, or changed to different content.  This page is dedicated to discussing ways of combatting that.

Proposal 1:
* Store hashes of each image in the DB
* When the frontend requests image data from our server to determine what images to display, include those hashes with the response
* The frontend can verify each image matches its hash when downloaded, and if it doesn't, the frontend can let the server know
* If the server is told an image no longer matches its hash, it can query the web site itself to see if it's actually changed
  * Without checking it on the backend, a malicious user could tell the server that images don't match their hash even if they do, leading to unnecessary deletions
  * A malicious user could still circumvent this by creating a server that serves a specific image _only_ when the requestor's IP matches that of our server, thereby serving acceptable content to our server and malicious content to the end user.
* Alternatively or additionally, the server could automatically delete an image if it has received enough unique messages saying the image does not match
   * This may not work if a particular image is not often viewed, and therefore not often checked on the frontend.

Rebuttal
* I think we would have to use something like [crypto-js](https://github.com/brix/crypto-js)
* This would add to app size, I think their may be [simpler ways](http://stackoverflow.com/questions/18837735/check-if-image-exists-on-server-using-javascript) to check for the image existing
* If an image fails to match MD5 or other method, it doesn't necisarily mean the image doesn't exist anymore, simply means a client had trouble loading it, or could mean the source server is temporarily unavailable.

Proposal 2
* User flagged
* We probably will want 'flagging' for other reasons like _inappropriate_ or _not an earth photo_ we could have an option built in with such functionality to flag an image for removal for reason _no longer exists / won't load_