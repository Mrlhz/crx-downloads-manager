
## Installation
```bash
npm install chrome-downloads-manager
```

## Usage
```javascript
import { DownloadManager } from 'chrome-downloads-manager';

const manager = new DownloadManager();
manager.download({
  url: 'https://example.com/video.mp4',
  filename: 'video.mp4'
}).then(result => {
  console.log('Download complete:', result.delta);
});
```

### 📁 目录结构

```
src/
├── types.js                     # ✅ JSDoc 类型定义
├── utils/
│   └── constants.js             # ✅ DownloadState, DownloadErrorType
├── errors/                      # 自定义错误类
│   ├── DownloadError.js
│   └── SaveFileError.js
├── managers/
│   └── DownloadManager.js       # ✅ 下载管理器
├── services/
│   ├── ApiService.js
│   ├── DownloadService.js       # ✅ 优化：移除冗余
│   └── BatchDownloadService.js
├── factories.js                 # ✅ 工厂函数
├── legacy.js                    # ✅ 兼容旧 API
└── index.js                     # ✅ 统一导出
```


```sh
pnpm install rollup @rollup/plugin-node-resolve @rollup/plugin-commonjs @rollup/plugin-terser -D
```