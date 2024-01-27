`csp` ( Composable Stream Processing ) is a functional-like reactive
language that makes time-series stream processing simple to do.  The
main reactive engine is a c++ based engine which has been exposed to
python ( other languages may optionally be extended in future versions
).  CSP applications define a connected graph of components using a
declarative language ( which is essentially python ).  Once a graph is
constructed it can be run using the c++ engine.  Graphs are composed of
some number of "input" adapters, a set of connected calculation "nodes"
and at the end sent off to "output" adapters.  Inputs as well as the
engine can be seamlessly run in simulation mode using historical input
adapters or in realtime mode using realtime input adapters.

# Contents
- [0. Introduction](https://github.com/Point72/csp/wiki/0.-Introduction)
- [1. Generic Nodes (csp.baselib)](https://github.com/Point72/csp/wiki/1.-Generic-Nodes-(csp.baselib))
- [2. Statistics Nodes (csp.stats)](https://github.com/Point72/csp/wiki/2.-Statistics-Nodes-(csp.stats))
- [3. Adapters](https://github.com/Point72/csp/wiki/3.-Adapters)
- [4. Dynamic Graphs](https://github.com/Point72/csp/wiki/4.-Dynamic-Graphs)
- [5. Profiler](https://github.com/Point72/csp/wiki/5.-Profiler)


# Roadmap

**Adapters**
- Redis
- Slack

**Extensions**
- csp-gateway: Application development framework, built with [FastAPI](https://fastapi.tiangolo.com) and [Perspective](https://github.com/finos/perspective)

**Other**
- Interactive graph viewer


