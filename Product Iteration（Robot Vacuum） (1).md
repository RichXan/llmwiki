# Product Iteration（Robot Vacuum）

[TOC]

## FAQ

| 买家的真实问题 | 不太行 | 换个写法（官方口径） |
| --- | --- | --- |
| 1. 扫地机器人噪音大吗？会不会影响休息？ | 采用静音科技，完全不用担心吵。 | 不会明显影响。机器工作音量低于 60 分贝[^1]，约等于正常交谈音量；可在 App 中预约外出时段清扫。需要更低噪音时，可在 App 内选择「安静模式」，吸力相应下调，具体参数见官网产品规格页。 |
| 2. 拖地干净吗？边角位置能清洁到吗？ | 拖得非常干净，边边角角都能拖到。 | 能覆盖绝大多数区域。采用先吸后拖方式，配合加压旋转拖布；极窄墙角可能少量残留，属圆形机身普遍情况，可开启「沿边补拖」模式二次清洁，设置方法见 App 使用指南。 |
| 3. 床底下可以进去打扫吗？ | 可以的，哪里都能打扫。 | 可以。机身高度约 10 厘米[^2]，可进入大多数床底、沙发底；低于此高度或有电线杂物的区域，建议先整理或设为禁扫区。覆盖情况可在 App「清扫地图」中查看。 |
| 4. 吸力足吗？能吸走地毯和缝隙里的灰尘吗？ | 吸力超大，什么灰尘都能吸走。 | 足够。以致净大师 S60 Pro 为例，吸力 33000Pa[^3]，大颗粒物清扫率接近 100%；遇到大面积地毯会自动增强吸力，也可在 App 中手动开启「地毯增压」模式。 |
| 5. 操作简单吗？会缠头发吗？基站要定期拆洗吗？ | 操作很简单，老人小孩都会用。 | 操作简单：App 一键启动，支持远程预约。滚筒式设计毛发拾取率高，基站自动集尘，无需每次拆洗；建议每 1-2 个月清洗一次水箱和集尘袋[^4]，耗材寿命可在 App「耗材管理」中查看。 |
| 6. 哪个型号好？怎么选？ | 都很好，闭眼入不踩坑。 | 按需求选择：有宠物、重深度清洁建议致净大师 S60 Pro（33000Pa + 机械臂）；预算有限、小户型选 S60 标准版。两款均支持自动集尘与 App 远程控制，参数对比见追觅官网产品页。 |
| 7. 有安装师傅上门吗？需要自己组装吗？ | 不用安装，到手就能用。 | 无需上门安装。发整机，撕开防撞条、放置基站、通电后按 App 引导配网即可，全程约 10 分钟；如遇问题可联系 App 内在线客服，提供图文与视频教程。 |
| 8. 人不在家的时候它能自己工作吗？ | 能，它自己可聪明了。 | 可以。连接 Wi-Fi 后可在 App 远程启动、暂停或预约清扫；家中网络需为 2.4GHz 频段[^5]。设置教程见官网使用指南，上门服务可拨打官方售后热线 400-660-6789[^6]。 |

[^1]: 数据来源：追觅官网「致净大师 S60 Pro」产品规格页（工作音量参数）。
[^2]: 数据来源：追觅官网产品规格页（机身高度/可通过高度说明）。
[^3]: 数据来源：追觅官网「致净大师 S60 Pro」产品页（吸力标称值 33000Pa）。
[^4]: 数据来源：追觅官网使用指南（耗材保养建议章节）。
[^5]: 数据来源：追觅官网使用指南（网络环境要求：仅支持 2.4GHz Wi-Fi）。
[^6]: 数据来源：追觅官方售后服务页（服务热线 400-660-6789）。

## Improvement Plan 1: Pet Hair Cleaning

- **Pain Point**: Cat hair sticks everywhere and is hard to clean up; the roller often gets tangled with long hair.
- **Thinking Process**: Pet owners need strong suction and an anti-tangle design, because tangled hair reduces cleaning
power and requires manual cutting.
- **Improved Design**: Increase suction power and use an anti-tangle rubber roller, so hair is cut and sucked in
automatically without manual cleaning.

Process from problem to launch:

```mermaid
flowchart LR
    A[Start] --> B{Classify feedback}
    B -->|High frequency| C[Kick off anti-tangle roller project]
    B -->|Occasional| D[Record and observe]
    D --> A
    C --> E[Design higher suction and rubber roller]
    E --> F{Prototype test passed?}
    F -->|No| E
    F -->|Yes| G[Trial production]
    G --> H{Yield rate OK?}
    H -->|No| E
    H -->|Yes| I[Launch]
    I --> J[Collect new feedback]
    J -->|New issues| A
```

## Improvement Plan 2: Smart Obstacle Avoidance

- **Pain Point**: The robot may hit table legs or get stuck under the bed.
- **Thinking Process**: In small apartments with lots of furniture, users worry about damage to both furniture and the
robot. A smarter navigation system is needed.
- **Improved Design**: Add 3D structured light sensors and AI obstacle recognition, so the robot can detect furniture
legs, cables and low gaps, and slow down or reroute automatically.

Process from problem to launch:

```mermaid
flowchart LR
    A[Start] --> B{Classify the issue}
    B -->|Weak avoidance| C[Kick off 3D light and AI project]
    B -->|Bad mapping| D[Route to mapping team]
    D --> E[Re-evaluate after optimization]
    E --> B
    C --> F[Sensor selection and training]
    F --> G{Lab test passed?}
    G -->|No| F
    G -->|Yes| H[Home grey-scale test]
    H --> I{Collision rate low?}
    I -->|No| F
    I -->|Yes| J[Launch via OTA]
    J --> K[Monitor collision data]
    K -->|Abnormal| A
```

## Improvement Plan 3: Automatic Sweep and Mop

- **Pain Point**: Users are too tired after overtime work to mop the floor when getting home.
- **Thinking Process**: Users want the cleaning to finish while they are away, without any manual effort before or
after.
- **Improved Design**: Support scheduled cleaning through the mobile app, and add an auto wash-and-dry base station, so
the mop is cleaned and dried automatically after each task.

Process from problem to launch:

```mermaid
flowchart LR
    A[Start] --> B[Research scheduled cleaning and mop washing]
    B --> C{Feasible?}
    C -->|No| B
    C -->|Yes| D[Design app scheduling and base station]
    D --> E[Development]
    E --> F{Wash and dry test passed?}
    F -->|No| E
    F -->|Yes| G[Internal beta]
    G --> H{Mop cleanliness OK?}
    H -->|No| D
    H -->|Yes| I[Launch]
    I --> J[Collect feedback]
    J -->|New needs| B
```

## Sequence Diagram

```mermaid
flowchart LR
    A[User] -->|Reports defect| B[Customer Service]
    B -->|Forwards issue| C[Product Manager]
    C -->|Judges priority then raises request v1.1|      D[Developer]
    D -->|Evaluates feasibility| C
    C -->|Syncs progress| A
    D -->|v1.1 completed| C
    C -->|Verified and released| A
    A -->|Receives update| A2[User gets solution and timeline]
```

## Version Comparison Table

| Version | Release Content | Changes | Basis |
| --- | --- | --- | --- |
| v1.0 | Basic robot vacuum: sweep and mop, App remote control, auto dust collection | Initial features for daily cleaning | Early research: coverage and ease of use were main demands |
| v1.1 | Added anti-tangle roller, 3D light avoidance, wash-and-dry base station | Higher suction with rubber roller; 3D sensors with AI avoidance; base station washes and dries mop | Top 3 issues after v1.0: hair tangling, collisions, manual mop washing |
