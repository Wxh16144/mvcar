# car-call

挪车牌设计器 + 扫码拨号页，纯静态 HTML，托管在 unpkg 上。

## Usage

- 设计挪车牌：https://unpkg.com/car-call/design.html
- 拨号页：https://unpkg.com/car-call?tel=13800000000

在设计器里把二维码类型选成「网页中转」，二维码会指向拨号页，微信扫码也能拨号。

## URL

```
https://unpkg.com/car-call?tel=号码1,号码2&name=车主,家属&msg=提示语&theme=blue
```

只有 `tel` 必填。完整参数说明见 [index.html](index.html) 开头的注释。

## Development

```bash
npm start
```

## License

MIT
