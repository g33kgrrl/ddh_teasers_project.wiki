## Proposal
Add short teaser phrases to invite community involvement for queries that have no instant answer

## Required Tasks
* Communicate with management and other interested parties to determine the preferred appearance, parameters, and implementation
* Research and become more familiarized with functionality and structure of the existing code, to determine the best means of detecting whether an Instant Answer has already been triggered
* Write a unit test that checks for the “Instant Answer” teaser
* Create a simple “Instant Answer” teaser that initially triggers for every query
* Ensure that the unit test passes, and adjust as necessary
* Modify the unit test to perform queries that have existing Instant Answers, and esoteric queries that do not
* Ensure that the test behaves as expected, and the teaser is triggered reliably for all test cases
* Revise the test to check that the teaser is not shown for queries with Instant Answers, and ensure that it fails where expected
* Implement detection for a previously triggered Instant Answer, and modify triggering based on the results of that detection
* Check that the test passes for all queries, and adjust as needed

### Extra Functionality
* Communicate with management and other interested parties, to propose and seek approval for a few initial teaser blurbs to be added to a pool of message selections
* Research and determine the best means of storing multiple teasers; this may be as simple as creating an external plain text file
* Create the needed data structure or external file and add several teaser phrases
* Devise and implement a means of randomizing messages, if needed (not necessary for a Perl hash, as they are already randomized internally)
* Modify the unit test to read the data structure or external file, and compare against all values to determine pass or fail for each test case
* Check that the test passes for all cases, and revise as needed

## Estimated Time Frame
As I must balance this project with full-time work and school responsibilities, I would estimate completion time to be within four to six weeks.  This includes time for discussions with management and the DuckDuckHack community, researching and learning my way around the code base, active development and testing, and a bit of padding in case of unexpected setbacks. I watched several of the tutorial videos to help get me started, and found them to be extremely helpful. I used the information in the walkthroughs to successfully set up my development environment is already set up, and am currently working on issue “Factors: Negatives will not appear #4245” with a specific solution partially implemented. I have based the above estimate on the clarity and scope of the tutorials as well as my experience with the code base, which seems to be well-organized with a structure that is logical and understandable.

## Conclusion
I am excited about the prospect of collaborating with DuckDuckGo and the DuckDuckHack community to make what I believe to be meaningful contributions to future growth and development. Please feel free to contact me with any questions or suggestions.