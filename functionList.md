extractFeatures
    Call ImageRecognition
    Get Classes

sendAudio
    Rescuee Speaks
        WS Rescuee -> Server
    Speech to Text
        WS Server -> Rescuer
    Display to Rescuer

sendText
    Rescuer Types
        WS Rescuer -> Server
    Text to Speech
        WS Server to Rescuees

generateProgressObject

getFromGit
    {
        user
        repo
        branch
        path
        file
        extension
    }
    Generate URL
    Fetch
    Relay

sendToRescuer
    Remove session
    Send

sendToRescuees
    Remove session
    Send

validate imgs and classes
