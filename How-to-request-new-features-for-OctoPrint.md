First, please note that Gina herself is quite open to legitimate feature requests for OctoPrint from regular OctoPrint users. Otoh, Gina's time is finite, so please read the below guidelines before you post a new feature request in the issue tracker. Thank you!

---

From Wikipedia:

_Feature creep, creeping featurism or featuritis is the ongoing expansion or addition of new features in a product, such as in computer software. Extra features go beyond the basic function of the product and so can result in over-complication rather than simple design._

----

/irony mode on/

We'll assume you had this great idea (yes, _of course_ it's a great idea!) for **a new killer feature** for OctoPrint and you have decided to share it with the rest of the world, and you'll want to have it implemented by somebody else (e.g. Gina) because unfortunately you don't have the time to do it yourself.

/irony mode off/

----

Right... Please, think twice about requesting a new feature by creating a new issue in the issue tracker.
Before you decide to go ahead and post your new feature request, try to think about the following:

* Make sure you are sober, then ask yourself: does your new "feature" make any sense?

* Can you implement it yourself? If you can, just do it: fork OctoPrint and write your own code. When you have it working and debugged and documented, make a pull request and share it with the rest of the community.

* If you can't implement it yourself, think about how easy/hard it would be for an OctoPrint developer (e.g. Gina) to implement it. Is it a realistic request or not? For example, any request for a feature that requires the implementation of a G-code parser in OctoPrint is most likely unrealistic in terms of the time and effort required to implement and debug it.

* How useful would this new feature be for the majority of OctoPrint users i.e. apart from you?

* Avoid "featuritis"! Please note that OctoPrint is not a network manager, nor is it an operating system, nor is it a file manager, nor is it a video editor. The core function of OctoPrint is to provide a neat web interface for any 3D printer; anything beyond that is an auxiliary feature and these are only implemented if they serve a purpose within the main purpose of OctoPrint. If there are other programs that allow you to implement your new feature on the OctoPrint host, then use these programs and do not request that the feature be implemented within OctoPrint.

* A similar point is to avoid confusing OctoPi and OctoPrint. OctoPi is a Raspbian distribution pre-configured to run OctoPrint. If you want a new feature added to OctoPi, ask on the OctoPi issue tracker.

Once you have spent some time (let's say: a couple of days minimum) thinking critically about your new feature request for OctoPrint and have determined that the world at large absolutely cannot live without it, and have decided to post it in the Issue Tracker, please precede it with the [Request] label so that it's easier to spot among the hundreds of other open issues.

