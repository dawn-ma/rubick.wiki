upx文件本质是对插件目录进行了封包 https://yuanliao.info/d/6534

我让ChatGPT编写了一个nodejs的小脚本，可以从upx恢复至插件目录。
```
const fs = require('fs');
const path = require('path');
const compressing = require('compressing');
const asar = require('asar');

// 检查命令行参数是否提供了要处理的文件路径
if (process.argv.length !== 3) {
  console.error('请提供要处理的文件路径作为命令行参数！');
  process.exit(1);
}

// 获取要处理的文件路径
const filePath = process.argv[2];

// 检查文件是否存在
if (!fs.existsSync(filePath)) {
  console.error(`文件 '${filePath}' 不存在！`);
  process.exit(1);
}

// 获取文件名和后缀名
const fileName = path.basename(filePath);
const fileExt = path.extname(fileName);

// 检查文件后缀是否为.upx
if (fileExt !== '.upx') {
  console.error('文件必须具有.upx扩展名！');
  process.exit(1);
}

// 解压.upx文件
async function upxExtract(upxPath) {
  try {
    const folderPath = upxPath.replace('.upx', '');
    await compressing.gzip.uncompress(upxPath, folderPath + '.asar');
    console.log('已解压.gz文件');

    // 使用asar库解压.asar文件
    await asar.extractAll(folderPath + '.asar', folderPath);
    console.log('已解压.asar文件');
  } catch (error) {
    console.error('处理文件时出错:', error);
  }
}

upxExtract(filePath);
```

注意，在用这个脚本获得了原有目录之后，你还需要：

修改 plugin.json 为 package.json，并使其满足 Rubick 的要求。
参考Rubick的文档安装插件：
https://rubickcenter.github.io/rubick/dev/#%E5%BC%80%E5%8F%91-ui-%E6%8F%92%E4%BB%B6