REST:GET UI.HTML
	REST:GET Styling
	REST:GET JS
	Websocket Rescuer -> Server:
		{start}

		Rescuer <- {
			Server:getFromGit(gameDescription),
			getFromGit(getFromGit) -> progress
		}

Rescuer Types
	Websocket Rescuer -> Server <- { text }


Rescuee
	Rescuee -> Server <- {img}


Start
	Serve Web
	Get start back
	Send game info and state to clients

Image receive
	
