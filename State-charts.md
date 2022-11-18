States for which a visual behaviour is specified are marked with an asterisk (*)

```mermaid
stateDiagram-v2
    [*] --> Root

    state Root {
        [*] --> asrtts
        --
        [*] --> dm
    }
```

```mermaid
stateDiagram
    state asrtts {
    direction LR
    [*] --> initialise
    initialise --> ready
    state ready {
      direction LR
      [*] --> idle
      idle --> waitForRecogniser      
      waitForRecogniser --> recognising*
      state recognising* {
         direction TB
         [*] --> noinput
         inprogress
         match
         final
         pause* 
      }
      state speaking {
         [*] --> go*
         paused*
      }
      idle --> speaking
      speaking --> idle
      recognising* --> idle
      recognising* --> waitForRecogniser
    }
    }

```

```mermaid
stateDiagram
    state dm {
    direction LR
    [*] --> getPages
    getPages --> idle*
    getPages --> fail
    idle* --> init*
    init* --> tdm
    }
```