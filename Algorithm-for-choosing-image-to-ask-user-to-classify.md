Note: variables such as `n` and `m` vary between bullet points

Definition of classification
* Location (lat/lon) known to a fair degree of accuracy
* Tags added 

Goals:
* Get many images classified
* Get accurate classifications
* Favor new images over old images

Ideas for choosing location to show:
* Pick newest unclassified, allowable image
* Image is not allowable for a user if a user has already classified 
* If an image has at least `n` location classifications, and `m%` of them are within a certain region, consider it classified
  * Have to choose `n` and `m`.  `n` can increase as we get more users.
* Possibly give weights to each classification's trustworthiness based on how often that user's classifications fall in the ultimately accepted regions and how many classifications that user has done

Ideas for tagging:
* Show no tags to first `n` people
* After that, show most common tags for each image, so that users can confirm or deny them
  * Possibly also allow adding new tags even after `n` people

Ideas for blacklisting users
* If a user tags a certain percent of images wrong, blacklist them, since they are not contributing much to the site
* Maybe warn them first