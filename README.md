<h1 align="center">Võ Nhật Huy</h1>

<p align="center">
  <strong>Embedded Systems &amp; IoT Developer</strong><br>
  <a href="https://www.linkedin.com/in/huy-v%C3%B5-8a7081313">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:vohuy1275@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://www.facebook.com/share/18CYCTUg1i/?mibextid=wwXIfr">Facebook</a>
</p>

I build robots that can hold a conversation and smart home systems that understand Vietnamese. I write C++ firmware for ESP32 boards and develop Python services and web interfaces for connected devices.

## Selected projects

### [GDU Robot Assistant](https://github.com/nhathuy09/RobotAssistantGDU)

I built a voice interface for a robot at Gia Định University. A wake word starts a conversation with Gemini Live. I put motor commands on a [separate queue](https://github.com/nhathuy09/RobotAssistantGDU/blob/2db712494b3ac4a378228b836f6b595a873921ef/core/gemini_api.py#L224-L247) so the robot can turn while it talks.

`Raspberry Pi` `Python` `asyncio`

### [Smart Home Assistant](https://github.com/nhathuy09/smart-home-system)

*“Tắt đèn sau 30 phút”* means “Turn off the lights in 30 minutes.” One of [four specialized agents](https://github.com/nhathuy09/smart-home-system/blob/41b056355796f58901a1bf2997d66a8f7e0b3df3/my_agent/agent.py#L24-L139) schedules the request in PostgreSQL. When the timer expires, the controller sends the command to an ESP32 over MQTT.

`ESP32` `MQTT` `Google ADK`

### [Automated Toll Gate](https://github.com/nhathuy09/ETC_system)

An ESP32-CAM photographs each vehicle as it approaches. YOLO locates the license plate and PaddleOCR reads it. The [toll service](https://github.com/nhathuy09/ETC_system/blob/856650930f305963488b74df8d3b05d74cda9121/handle.py#L130-L170) checks the prepaid balance, deducts the fee, and signals the gate to open.

`FastAPI` `Node-RED` `MySQL`

### [Smart Building Energy Analytics](https://github.com/nhathuy09/Smart_building_energy_analytics/tree/main/notebooks/smart_building_energy)

I compared [503,910 power readings](https://github.com/nhathuy09/Smart_building_energy_analytics/blob/70c54c1d7cee3db24ade6ee698192e993134424e/notebooks/smart_building_energy/reports/final/project_final_summary.json) with hourly averages to flag unusual demand. A Grafana dashboard shows when demand peaks and which appliances use the most energy.

`Kafka` `Apache Spark` `Cassandra`

**More projects** &nbsp; [JavaFX staff manager](https://github.com/nhathuy09/MyJavaProject) · [Coffee shop storefront](https://github.com/nhathuy09/Web_coffee)

## GitHub contributions

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nhathuy09/nhathuy09/output/github-contribution-grid-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/nhathuy09/nhathuy09/output/github-contribution-grid-snake.svg" alt="Snake moving through nhathuy09's GitHub contributions" />
  </picture>
</p>
