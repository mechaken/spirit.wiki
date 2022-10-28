# クラス図

```mermaid
classDiagram
AbstractMdLed --|> MbedMdLed
    class AbstractMdLed {
        <<abstract>>
        - Mode _mode
        -write_base(int value) int virtual
        -read_base() int virtual
        +write(State type) int
        +write(int value) int
        +read() int
        +mode(Mode type) int
        +error() int
        +run() void
        +period() int
    }

    class MbedMdLed {
        -write_base(int value) int override
        -read_base() int override
    }
```
