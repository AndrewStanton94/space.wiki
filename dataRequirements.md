Things get dumped onto payload
Move them to a more structured location where possible

{
	payload:{
		progress
			act
			scene
			imgClasses[[]]
			selectedClasses[[]]

		gameDescription
			name
			description
			gameIntro
			successMessage
			failureMessage
			acts[
				actIntro
				scenes[
					sceneIntro
					correctImage
					correctClass
				]
			]

		speech	// Output from text to speech


	}
	||
	Repo Response String

	repoArgs:{	// Info to create a URL to retrieve data from a repo
		user:
		repo:
		branch:
		path:
		file:
	}

	url:	// URL prepared for the http request node

	moveTo:	// Atribute to be used for payload restoration

	imgClasses:	// For the current image. Protects from overwriting. Client uses progress object to retrieve data

	result: Incomplete | Complete | Don't match | Progression	// Of Class validation

	transcription
}
