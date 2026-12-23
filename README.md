# Mohammadamin Jahanimajd

I build and test software for connected devices. My work at the University of Messina focuses on a practical question. When a robot or sensor reports an alert late, how much time went into computation, communication and waiting in a queue?

I hold a BSc in Computer Science and am pursuing an MSc in Engineering in Computer Science in Messina, Italy.

## Two experiments you can inspect

### [IoT telemetry and QKD service monitoring](https://github.com/Aminjahanimajd/mqtt_env_monitor/tree/qkd-service-dashboard)

I separated the MQTT recorder from the dashboard on a two-board Raspberry Pi 4 testbed. Across 15 trials the recorder matched **627 of 627 messages accepted by the client**. The publisher skipped another 48 scheduled sends during disconnects.

In 18 scheduling trials I compared three ways to queue readings and synthetic alarms. With scarce simulated key credits, prioritizing alarms delivered **45 of 45 confirmations within two seconds**, compared with **0 of 45** under FIFO. The trade-off was five fewer samples stored by the cutoff (222 vs. 227 of 240). The boards and network were physical. Key supply was simulated.

[Inspect the measurements and rerun the checks](https://github.com/Aminjahanimajd/mqtt_env_monitor/tree/qkd-service-dashboard/evidence)

### [Cooperative fire detection with two UAVs](https://github.com/Aminjahanimajd/Tiered-Edge-AI-Architecture-for-Cooperative-UAV-Based-Industrial-Fire-Detection)

For my bachelor’s thesis, I built a ROS 2 prototype in which a second drone checks a fire alert with its own camera. Vectorizing the decoder reduced mean pipeline time **from 204.324 to 57.049 ms** in two 50-call runs with synthetic inputs. I tested the hardware on a stationary bench and flight control in simulation.

## More projects

| Project | What you can explore |
| --- | --- |
| [Raspberry Pi captive portal](https://github.com/Aminjahanimajd/RPi_Captive_Portal) | Wi-Fi access control with Flask and SQLite, plus a two-node Docker demonstration of XOR key sharing and simulated storage. |
| [Linux resource monitor](https://github.com/Aminjahanimajd/linux_disk_monitor) | How a PySide6 dashboard compares CPU, memory, temperature and network readings with moving baselines. |
| [OmniTrade AI](https://github.com/Aminjahanimajd/OmniTradeAI) | A team project tracing financial analysis from source evidence to a report using FastAPI, Redis Streams and React. |
| [CUDA route planner](https://github.com/Aminjahanimajd/cuda-digital-twin) | A CuPy demonstration that selects among four predefined routes for a simulated robot. |
| [Battle Arena](https://github.com/Aminjahanimajd/battle-arena) | A JavaFX strategy game with separate game rules, engine and interface layers. |
| [Telecom churn prediction](https://github.com/Aminjahanimajd/Tele_Customer_Churn) | Comparing scikit-learn classifiers on a documented train/test split. |

## Contact

I’m interested in research and engineering roles in edge computing, robotics and Python systems based in Italy or open to remote work from Italy.

[LinkedIn](https://www.linkedin.com/in/mohammadamin-jahani-majd-481b6033a/) · [Email](mailto:mo.jahanimajd@gmail.com)
