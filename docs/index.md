# ABB RWS Client Python RW6

This page is generated from the project README.

---

<!--
SPDX-FileCopyrightText: 2026 C. RACINET

SPDX-License-Identifier: MIT
-->

<div align="center">

# ABB RWS6 Python Client

**Async Python client for ABB Robot Web Services (RWS) on RobotWare 6 controllers.**

Read and write RAPID variables, start and stop program execution, handle mastership, access I/O signals and subscribe to controller events, all from `asyncio`.

[![Pipeline](https://gitlab.com/robothub/abb-rws-client-python-rw6/badges/main/pipeline.svg)](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/pipelines)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/blob/main/LICENSE)
[![REUSE compliant](https://img.shields.io/badge/REUSE-compliant-green.svg)](https://reuse.software/)
[![Python 3.11](https://img.shields.io/badge/python-3.11-blue.svg)](https://www.python.org/)
[![Docs](https://img.shields.io/badge/docs-online-blue.svg)](https://clement-racinet.github.io/abb-rws-client-python-rw6/)
[![SWH](https://archive.softwareheritage.org/badge/origin/https://gitlab.com/robothub/abb-rws-client-python-rw6/)](https://archive.softwareheritage.org/browse/origin/?origin_url=https://gitlab.com/robothub/abb-rws-client-python-rw6)

[Documentation](https://clement-racinet.github.io/abb-rws-client-python-rw6/) ·
[Examples](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples) ·
[Report a bug](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/issues) ·
[Cite this software](#citation) ·
[Version française](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/blob/main/README.fr.md)

</div>

> **Scope:** RobotWare 6 only (ABB IRC5). RobotWare 7 / OmniCore uses a different API and is out of scope.

---

## Why this library?

ABB IRC5 controllers running **RobotWare 6** expose their state through the
[Robot Web Services (RWS)](https://developercenter.robotstudio.com/api/rwsApi/)
REST API. Calling it by hand means handling HTTP Digest authentication, the `ABBCX` session cookie, mastership and RAPID data serialization yourself.

This library does that for you:

- **Async first**: built for `asyncio`, with a synchronous wrapper (`RWSClientSync`) when you need one.
- **Two layers**: one function per RWS endpoint (`rws/`) and composed helpers (`highlevel/`).
- **RAPID-aware**: converts `num`, `bool`, `string`, arrays and `robtarget` to and from Python.
- **Typed**: ships a `py.typed` marker.
- **Tested**: 759 unit tests, 96 % coverage, linted with `ruff`.
- **Open and archived**: MIT license, [REUSE](https://reuse.software/) 3.3 compliant, archived on [Software Heritage](https://archive.softwareheritage.org/browse/origin/?origin_url=https://gitlab.com/robothub/abb-rws-client-python-rw6).

## Features

| Domain           | Operations                                                        |
| ---------------- | ----------------------------------------------------------------- |
| Session          | HTTP Digest authentication, ABBCX cookie, automatic retry         |
| RAPID mastership | Acquire / release (`async with` context manager)                  |
| RAPID variables  | `get` / `set` for `num`, `bool`, `string`, `array`, `robtarget`   |
| RAPID execution  | Start, stop and read execution state (`running` / `stopped`)      |
| RAPID modules    | Load and manage modules                                           |
| I/O signals      | Read and write digital and analog signals                         |
| Controller       | Panel, motion system, CFG, event log, file service, subscriptions |

## Installation

The reference repository is on GitLab. GitHub is a mirror.

```bash
pip install git+https://gitlab.com/robothub/abb-rws-client-python-rw6.git
```

**Requirements:** Python 3.11 and an ABB controller running RobotWare 6, reachable over the network.

## Configuration

Options are read from environment variables, or from a `.env` file at the repository root:

| Variable         | Default        | Description               |
| ---------------- | -------------- | ------------------------- |
| `RWS_HOST`       | none           | ABB controller IP address |
| `RWS_USER`       | `Default User` | RWS username              |
| `RWS_PASSWORD`   | `robotics`     | RWS password              |
| `RWS_TIMEOUT`    | none           | HTTP timeout (seconds)    |
| `RWS_RAPID_TASK` | `T_ROB1`       | Target RAPID task name    |
| `RWS_LOG_LEVEL`  | `INFO`         | Log verbosity level       |

> Change the default credentials on real controllers.

## Quick start

Read and write RAPID variables (see [example 03](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/03)):

```python
import asyncio

from abb_rws_client_python_rw6 import RWSClient, RWSError, load_env
from abb_rws_client_python_rw6.highlevel.variables import (
    get_variable,
    set_variable_with_mastership,
)

load_env()


async def main() -> None:
    symbol = "RAPID/T_ROB1/ReadWriteVariable/gCounter"
    try:
        async with RWSClient() as client:
            counter = await get_variable(client, symbolurl=symbol)
            print("gCounter =", counter)

            new_value = str(int(counter) + 1) if counter.isdigit() else "1"
            await set_variable_with_mastership(client, symbolurl=symbol, value=new_value)
    except RWSError as exc:
        print("RWS error:", exc)


asyncio.run(main())
```

Start a RAPID program and wait for it to finish (see [example 02](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/02)):

```python
from abb_rws_client_python_rw6 import RWSClient
from abb_rws_client_python_rw6.highlevel.execution import (
    start_rapid,
    wait_until_stopped,
)


async def run_once() -> None:
    async with RWSClient() as client:
        await start_rapid(client, cycle="once")
        await wait_until_stopped(client, poll_interval=0.5)
```

## Examples

Each example is a runnable script. Most ship with the matching RAPID module (`.mod`) and a recorded `result.txt`.

| #   | Folder                                                                                         | Topic                                     |
| --- | ---------------------------------------------------------------------------------------------- | ----------------------------------------- |
| 01  | [`examples/01`](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/01) | Ping: controller state and operation mode |
| 02  | [`examples/02`](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/02) | Start and stop RAPID execution            |
| 03  | [`examples/03`](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/03) | Read and write RAPID variables            |
| 04  | [`examples/04`](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/04) | Load a RAPID module                       |
| 05  | [`examples/05`](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/05) | Read and write I/O signals                |
| 06  | [`examples/06`](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/06) | Subscriptions                             |
| 07  | [`examples/07`](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/07) | Write a `robtarget` array                 |
| 08  | [`examples/08`](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/08) | Subscription priority                     |
| 09  | [`examples/09`](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/tree/main/examples/09) | RAPID symbol properties                   |

```bash
pixi run python examples/03/read_write_variable.py
```

Full documentation and API reference: <https://clement-racinet.github.io/abb-rws-client-python-rw6/>

## Architecture

```text
abb_rws_client_python_rw6/
├── core/                # RWSClient (async) + RWSClientSync, exceptions, serializers, .env loader, logger
├── rws/                 # 1 function = 1 HTTP endpoint (auto-generated)
│   ├── ctrl/
│   ├── iosystem/
│   ├── rapid/
│   ├── rw/
│   ├── users/
│   └── ...              # cfg, elog, panel, motionsystem, vision, subscription...
└── highlevel/           # Composed wrappers (no direct HTTP)
```

> `rws/` is **auto-generated** by `utils/generator/main.py`. Do not edit it by hand.

## Development

The project uses [pixi](https://pixi.sh) to manage the environment.

```bash
git clone https://gitlab.com/robothub/abb-rws-client-python-rw6.git
cd abb-rws-client-python-rw6

pixi install
cp .env.example .env      # then set the robot IP and credentials

pixi run test
pixi run lint
pixi run format
```

## Related projects

- [TRAJCENTER](https://github.com/Clement-RACINET/TRAJCENTER): trajectory transfer to ABB robots, built on this client.
- [py-init-tools](https://gitlab.com/dev-tools-cr/python/py-init-tools): project initialization, licensing and versioning.
- [py-doc-tools](https://gitlab.com/dev-tools-cr/python/py-doc-tools): documentation generation.
- [py-structure-tools](https://gitlab.com/dev-tools-cr/python/py-structure-tools): project structure tools.

## Citation

If you use this software in your work, please cite it. The metadata is in [`CITATION.cff`](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/blob/main/CITATION.cff).

[![SWH](https://archive.softwareheritage.org/badge/swh:1:dir:01f17118b76db8957ad2ee78d2291de4b4f44aab/)](https://archive.softwareheritage.org/swh:1:dir:01f17118b76db8957ad2ee78d2291de4b4f44aab;origin=https://gitlab.com/robothub/abb-rws-client-python-rw6;visit=swh:1:snp:fdfa86880269f1b2eadd3c5103dcd3bcc26bdbd7;anchor=swh:1:rev:27196536f19b30ee62b8fecc8139fe6623780fb9)

- **Software Heritage identifier:** `swh:1:dir:01f17118b76db8957ad2ee78d2291de4b4f44aab`

## License

Released under the [MIT License](https://gitlab.com/robothub/abb-rws-client-python-rw6/-/blob/main/LICENSE). The project follows the [REUSE](https://reuse.software/) specification.

© 2026 C. RACINET

<!-- Keywords: ABB, RobotWare 6, RWS, Robot Web Services, IRC5, RAPID, robot controller, industrial robot, asyncio, Python client, robotics, digest authentication -->

