# 开发指南 / Development Guide

## 项目架构

```
Scarecrow Skin MOD
├── Assets Layer
│   ├── 3D Models (FBX格式)
│   ├── Textures (PNG/TGA)
│   └── Materials (Shader定义)
├── Config Layer
│   ├── Configuration Files (INI)
│   └── Metadata
└── Script Layer
    ├── Main Script (Lua)
    └── Hook Functions
```

## 开发流程

### 1. 准备开发环境
- 安装 Unreal Engine (与游戏版本相同)
- 安装 3D建模软件 (Blender, Maya, 3ds Max等)
- 安装纹理制作工具 (Substance Painter推荐)
- 安装 Visual Studio (用于编译)

### 2. 创建3D模型

#### 步骤:
1. 在建模软件中创建稻草人模型
2. 应用游戏标准的骨骼绑定
3. 导出为FBX格式
4. 在Unreal Engine中导入并优化

#### 优化建议:
- 使用LOD（细节层级）系统
- 优化多边形数量
- 合并材质以提高性能

### 3. 纹理制作

#### 工作流程:
1. 在Substance Painter中导入模型
2. 手绘或使用预设创建纹理
3. 烘焙法线贴图
4. 导出所需贴图格式
5. 在Unreal Engine中应用

#### 导出设置:
- Base Color (Diffuse): PNG 8-bit
- Normal Map: PNG 16-bit
- Roughness: PNG 8-bit
- Metallic: PNG 8-bit
- Emissive: PNG 8-bit

### 4. 配置和脚本

#### Config文件编辑:
```ini
[Scarecrow]
ModelPath=assets/models/scarecrow_body.fbx
TexturePath=assets/textures/
MaterialName=Scarecrow_Material
```

#### 脚本编写:
使用Lua或C++编写MOD逻辑
- 初始化函数
- 资源加载函数
- 事件处理函数

### 5. 测试

#### 测试清单:
- [ ] 模型在游戏中正确显示
- [ ] 纹理贴图正确应用
- [ ] 动画正常工作
- [ ] 没有性能问题
- [ ] 兼容不同的显卡
- [ ] 在不同分辨率下测试

### 6. 打包和分发

```bash
# 创建发布包
mkdir release/
cp -r assets/ release/
cp -r configs/ release/
cp -r scripts/ release/
cp README.md release/
zip -r Scarecrow_Skin_MOD_v1.0.zip release/
```

## 常见问题

### Q: 如何调试脚本?
A: 使用Unreal Engine的调试器或添加日志输出

### Q: 纹理质量不好怎么办?
A: 增加纹理分辨率或改进美术设计

### Q: MOD与其他MOD冲突?
A: 检查文件路径和命名是否有冲突
