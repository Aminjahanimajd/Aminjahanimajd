# Mohammadamin Jahanimajd

I’m a master’s student in Engineering in Computer Science at the University of Messina, Italy. I studied Industrial Engineering before earning my Computer Science degree. I like working where software meets hardware, from a sensor on a Raspberry Pi to a robot deciding what to do with a camera frame.

I work with Python, Linux, Docker, MQTT and ROS 2. In my experiments I try to make each result easy to check. What did the device observe? What arrived at the receiver? How long did it take?

## Two experiments you can inspect

### [What happens to urgent alarms when an edge gateway reconnects?](https://github.com/Aminjahanimajd/mqtt_env_monitor/tree/qkd-service-dashboard)

I compared six scheduling policies in 72 trials on two Raspberry Pi 4 boards. Four policies confirmed **180 of 180 synthetic alarms within two seconds**. At a shorter, exploratory 500 ms deadline, priority with reserve confirmed 102 alarms versus 48 for weighted round robin. It also confirmed 22 fewer routine readings by the cutoff.

MQTT transport and storage ran on hardware. Key supply was simulated. A separate dashboard monitors MQTT readings and a simulated quantum key distribution (QKD) status service.

[Architecture and decision](https://github.com/Aminjahanimajd/mqtt_env_monitor/blob/qkd-service-dashboard/docs/pump-case.md) · [Trial data](https://github.com/Aminjahanimajd/mqtt_env_monitor/blob/qkd-service-dashboard/evidence/factorial/trials.csv) · [Rebuild the figure](https://github.com/Aminjahanimajd/mqtt_env_monitor/blob/qkd-service-dashboard/evidence/rebuild.py)

### [Cooperative fire detection with two UAVs](https://github.com/Aminjahanimajd/Tiered-Edge-AI-Architecture-for-Cooperative-UAV-Based-Industrial-Fire-Detection)

For my bachelor’s thesis, I built a ROS 2 prototype in which a second drone checks a fire alert with its own camera. Vectorizing the decoder reduced mean pipeline time **from 204.324 to 57.049 ms** in two 50-call runs with synthetic inputs. I tested the hardware on a stationary bench and flight control in simulation.

## More projects

| Project | What you can explore |
| --- | --- |
| [Raspberry Pi captive portal](https://github.com/Aminjahanimajd/RPi_Captive_Portal) | Six Flask and SQLite checks cover access decisions and audit records. A separate Docker demo models shared storage availability. |
| [Linux resource monitor](https://github.com/Aminjahanimajd/linux_disk_monitor) | How a PySide6 dashboard compares CPU, memory, temperature and network readings with moving baselines. |
| [OmniTrade AI](https://github.com/Aminjahanimajd/OmniTradeAI) | A team project tracing financial analysis from source evidence to a report using FastAPI, Redis Streams and React. |
| [CUDA route planner](https://github.com/Aminjahanimajd/cuda-digital-twin) | A CuPy demonstration that selects among four predefined routes for a simulated robot. |
| [Battle Arena](https://github.com/Aminjahanimajd/battle-arena) | A JavaFX strategy game with separate game rules, engine and interface layers. |
| [Telecom churn prediction](https://github.com/Aminjahanimajd/Tele_Customer_Churn) | Comparing scikit-learn classifiers on a documented train/test split. |

## Contact

I’m interested in research and engineering roles in edge computing, robotics and Python systems based in Italy or open to remote work from Italy.

[LinkedIn](https://www.linkedin.com/in/mohammadamin-jahani-majd-481b6033a/) · [Email](mailto:mo.jahanimajd@gmail.com)
