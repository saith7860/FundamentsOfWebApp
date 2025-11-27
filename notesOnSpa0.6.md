``` mermaid
sequenceDiagram
    participant browser
    participant server
    browser->>server:POST https://studies.cs.helsinki.fi/exampleapp/spa (user send the data in json format )
    activate server
    server->>browser:Sends 201 code.No https requests
    deactivate server
```