# Cảnh 3D trong video: Three.js và Blender

HyperFrames vẫn là engine chính (gọi `/hyperframes` trước). Tài liệu này nói phần 3D: skill nào dùng việc gì, quy tắc để render đúng, và cách nối Blender.

## 1. Skill nào dùng việc gì

| Việc | Đọc |
|---|---|
| Nối Three.js vào HyperFrames, chuyển động, camera, `AnimationMixer` | `.claude/skills/hyperframes-animation/adapters/three.md` (**luật chính**) |
| API Three.js r188: renderer, vật liệu, ánh sáng, hình khối, nạp `.glb`, shader, bloom | bảy skill `threejs-*` trong `.claude/skills/` |

Bảy skill `threejs-*` là bản chép nguyên văn từ [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills), commit
`9dd1234d3a3bbc23be6d0d46bce63c2962b940c6` (2026-12-23), giấy phép MIT ở cuối trang. Cố ý không chép `threejs-animation`: nó dạy vòng lặp
thời gian thực, trái với cách HyperFrames render. Mười skill còn lại (WebXR, tương tác chuột, React Three Fiber, vật lý...) không cần cho video hiện tại.

## 2. Khi hai bên vênh nhau, HyperFrames thắng

Skill `threejs-*` viết cho trang web chạy trực tiếp; video thì render từng khung hình. Vì vậy trong composition:

- Không `renderer.setAnimationLoop`, `requestAnimationFrame`, `THREE.Timer`, `THREE.Clock`, node `time`/`deltaTime` của TSL. Viết một hàm
  `renderAt(t)` và gọi nó từ sự kiện `hf-seek`; mọi thứ tính từ `t`.
- Animation trong `.glb`: `mixer.setTime(t)`, không `mixer.update(delta)`.
- Hậu kỳ: gọi `composer.render(0)`. Không dùng hiệu ứng nhớ khung trước (afterimage, TAA).
- Hạt, nhiễu: sinh từ seed cố định, không `Math.random()`.
- `setPixelRatio(1)` và kích thước cố định bằng khung video.
- Không nạp từ CDN: chép Three.js vào `assets/vendor/three/` (mục 3). Adapter và skill đều lấy ví dụ CDN; đừng theo chỗ đó.
- Root cần `data-duration`, và `data-no-timeline` khi composition không có timeline GSAP nào (thiếu thì `lint` báo lỗi).

## 3. Bắt đầu một cảnh

[`docs/examples/three-scene.html`](examples/three-scene.html) là cảnh mẫu 3 giây có phản xạ, bóng đổ và bloom. Chép thành `index.html` của
dự án, rồi vendor Three.js (chạy trong `videos/<tên>/`):

```bash
tmp=$(mktemp -d) && npm pack three@0.188.0 --pack-destination "$tmp" && tar xzf "$tmp"/three-0.188.0.tgz -C "$tmp"
mkdir -p assets/vendor/three/addons
cp "$tmp"/package/build/three.module.js "$tmp"/package/build/three.core.js "$tmp"/package/LICENSE assets/vendor/three/
for d in environments postprocessing shaders geometries; do cp -r "$tmp/package/examples/jsm/$d" assets/vendor/three/addons/; done
npm run check
```

Chỉ chép thư mục addon mà cảnh dùng (nạp `.glb` thì thêm `loaders` và `utils`).

Đã chạy ngày 2026-12-25 với `hyperframes@0.8.168`, `three@0.188.0`: `lint` và `check` đạt; render draft hai lần cho hình giống hệt nhau
(MD5 của luồng hình đã giải mã). Máy cloud không có GPU mất khoảng **2 phút 30 giây cho 3 giây** 1080p, nên trên VPS hãy giữ cảnh 3D ngắn, hoặc bỏ
bloom và bóng đổ, hoặc render trên máy có GPU. Chưa thử nạp `.glb`.

## 4. Blender (tùy chọn, chỉ trên máy của bạn)

[MCP for Blender](https://github.com/ahujasid/mcp-for-blender) (tên cũ `blender-mcp`) là một **MCP server**, không phải skill: nó điều khiển Blender đang
mở, nên không chạy được trong phiên cloud hay trên VPS. Hữu ích khi cần model riêng; xuất `.glb` vào `videos/<tên>/assets/` rồi dùng như trên.

1. Cài [Blender](https://www.blender.org/download/) và [uv](https://docs.astral.sh/uv/).
2. `uvx mcp-for-blender==2.7.0 install-addon`, rồi bật add-on **MCP for Blender** trong Edit → Preferences → Add-ons.
3. Nối với Claude Code, chỉ cho riêng bạn (không commit `.mcp.json`):

   ```bash
   claude mcp add blender -s local -e DISABLE_TELEMETRY=true -e BLENDER_MCP_SAFE_MODE=1 -- uvx mcp-for-blender==2.7.0
   ```

Cần biết trước khi bật: công cụ này cho AI **chạy mã Python tùy ý** trong Blender (safe mode chặn bớt, không phải sandbox), nên lưu file trước;
mặc định nó gửi thống kê sử dụng, dòng trên đã tắt; đừng bật mục chia sẻ dữ liệu trong add-on nếu không muốn gửi prompt và ảnh màn hình.
Model tải từ Sketchfab hay Poly Haven có giấy phép riêng, kiểm trước khi đăng. Phần Blender này viết theo tài liệu của tác giả, **chưa chạy thử**.

## 5. Giấy phép của các skill `threejs-*`

```
MIT License

Copyright (c) 2026 CloudAI-X

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
