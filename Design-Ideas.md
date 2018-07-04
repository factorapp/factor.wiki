Factor

- Models
    - You define struct, it defines server stubs (everything 404s) and client
        - Implementation done with net/rpc maybe?
        - Proof of concept for net/rpc: https://github.com/bketelsen/factor/pull/1
        - … not a single problem with us trashing that!
    - Client is not wired into anywhere else. It’s just avail for use
- Components
    - Use plush for templates (this is on hold)
