3D激光线FPGA算法研究分析


D:\Projects\
└── laser_scanner\                 # 项目根目录（整个仓库）
    ├── python\                    # Python 算法验证
    │   ├── algorithms\            # 你的算法实现
    │   │   └── xxx.py             # xx文件
    │   ├── testbench\             # 测试框架
    │   │   ├── test_xxx.py        # 主测试脚本
    │   │   └── utils.py           # PSNR 计算、图像对比
    │   ├── reference\             # 参考实现
    │   │   └── xxx.py
    │   └── requirements.txt       # pip install -r requirements.txt
    │
    ├── rtl\                       # Verilog 实现（以后放这里）
    │   ├── src\                   # RTL 源码
    │   └── sim\                   # 仿真目录
    │       ├── ut_xxxx            # 子模块仿真目录，包含仿真do脚本、Testbench
    │       └── ut_yyyy            # 子模块仿真目录，包含仿真do脚本、Testbench
    │
    ├── test_images\               # 测试素材
    │   └── patterns\              # 纯色/条纹等测试图
    │
    ├── docs\                      # 文档
    │   ├── algorithm_notes.md     # 算法推导笔记
    │   └── rtl_plan.md            # RTL 实现计划
    │
    ├── results\                   # 输出结果（Git 忽略）
    │   └── .gitignore             # *.png *.jpg
    │
    └── .gitignore                 # 仓库根忽略文件