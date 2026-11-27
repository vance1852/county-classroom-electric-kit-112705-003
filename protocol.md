# 资料协议

observations.ndjson 每行一条观测，seq 是连续的回放序号，at 是协议约定单位下的事件时间，device 是来源，kind 指明观测类型。ref 或 refs 只在类型约定给出时用来关联记录。除明示的设备独立时钟外，时间都按场地共同时间处理。

GET /observations?after=0&limit=16 返回游标之后的原始消息。GET /policy 读取现场设备与用途约定。POST /intents 收到包含 device、id、action 的结构时返回待交设备的传输凭据，实际作用另由设备观测确认。回放在进程关停时结束，不改输入资料。

port 是插口，wire id 表示独立的现场接线代次，连线更换后不可沿用已经观测的通道。applied 表明实际配置，received 仅表示台架收件。rail 从实际合成台架报告供给上限，在下一条 rail 之前有效。series 内所有样值归指定 wire，起止为左闭右开；需要成对的观测必须在相同实际时间范围内连续成立，记录带有效量程、参考与接线。换箱之后可运行另一轮。历史 handout 保存引用。 每个 adaptor 的 draw_mA 是它在该档连续观测时的最低可支持电流，使用同一路参考的数据才能作为一组。 reference_check 的 shared 是两套参考在同一次接线期针对相同校准输入的观测。zero_error_mV 为绝对零偏。参考互认可用于同一个 reference_group，且测量档和两侧零偏都必须满足实验约定。reference_group 指电气共地范围，彼此隔离的探针不使用同一份互认。
