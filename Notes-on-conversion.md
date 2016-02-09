# Creating custom H5P content types
* Looks impressively simple. Documented [here](https://h5p.org/tutorial-greeting-card).
* It looks quite easy to extend the list of supported content types in and H5P CoursePresentation, as shown [here](https://github.com/h5p/h5p-course-presentation/blob/master/semantics.json#L47-L65)

# Essay questions
* <s>Should be able to make something based on the Greeting Card tutorial, but with a [`text` input that uses a `textarea` widget](https://h5p.org/semantics#guides-header-3) instead of an image.</s>
* <s>On submission, the question would need to generate an [xapiEvent](https://h5p.org/documentation/api/H5P.XAPIEvent.html) with the submission content. </s>
  * Further documentation [here](https://h5p.org/documentation/x-api)
* <s>There's also a [question on the H5P forum about this](https://h5p.org/node/3969). If we create a new content type, we should post about it there. </s>
* This project has been started and [has a repo](https://github.com/tunapanda/h5p-essayquestion). The forum post mentioned above [has been updated](https://h5p.org/comment/3729#comment-3729) with a link to it. 

# Question pools
* <s>It looks like we could create a QuestionSet content type that is actually a [group](https://h5p.org/semantics#guides-header-7) of question instances, with a setting in the `semantics.json` for the number of questions in the set to show, and logic in `QuestionSet.js` to grab that many of the questions in the set at random and render them. </s>
* Even better! There is already a [Question Set type](https://github.com/h5p/h5p-question-set), so that stands to save us a fair amount of work. We'd just need to add a "display X questions" setting and adjust the grading to account for it (instead of assuming the total possible score is based on the number of defined questions). 