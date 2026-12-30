<template>
  <div class="weq-tool">
    <p class="weq-tool-title">login.db 在线检查</p>
    <p class="weq-tool-desc">
      把本机的 <code>login.db</code> 拖进来，先在浏览器里看清它到底是什么布局、密钥该从哪来，
      再决定用哪条链路解密。文件不会离开浏览器，也不会上传。
    </p>

    <div class="weq-tool-field">
      <label for="login-db-file">选择 login.db</label>
      <input id="login-db-file" type="file" @change="onFile" />
    </div>

    <p class="weq-tool-hint">
      库布局：Windows 是 <code>&lt;数据根&gt;/nt_qq/global/nt_db/login.db</code>；
      Linux / macOS 主库在 <code>&lt;数据根&gt;/global/nt_db/login.db</code>，
      另有一份较小的副本在 <code>&lt;数据根&gt;/nt_qq/global/nt_db/login.db</code>，两份都要读。
      <code>login.db</code> 使用全局固定预登录密钥，不属于单个账号，因此无需从内存扫描密钥，也不按
      <code>md5(md5(uid) + rand)</code> 派生。
    </p>

    <p v-if="error" class="weq-tool-error">{{ error }}</p>

    <div v-if="rows.length" class="weq-tool-out">
      <div v-for="row in rows" :key="row.key" class="weq-tool-row">
        <span class="weq-tool-key">{{ row.key }}</span>
        <span class="weq-tool-val">{{ row.value }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const rows = ref([]);
const error = ref('');

const hex = (bytes) => Array.from(bytes, (b) => b.toString(16).padStart(2, '0')).join(' ');
const ascii = (bytes) =>
  Array.from(bytes, (b) => (b >= 0x20 && b < 0x7f ? String.fromCharCode(b) : '.')).join('');

async function onFile(event) {
  rows.value = [];
  error.value = '';
  const file = event.target.files?.[0];
  if (!file) return;

  const bytes = new Uint8Array(await file.arrayBuffer());
  if (bytes.length < 64) {
    error.value = '文件太小，不像是 SQLite 库。';
    return;
  }

  // QQ 库在 SQLCipher 页前叠了 1024 字节私有头；标准布局没有这一段。
  const header = bytes.slice(0, 16);
  const looksPlain = ascii(bytes.slice(0, 15)) === 'SQLite format 3';
  const qqLayout = !looksPlain;
  const pageOffset = qqLayout ? 1024 : 0;
  const salt = bytes.slice(pageOffset, pageOffset + 16);
  const printable = salt.every((b) => b >= 0x20 && b < 0x7f);

  rows.value = [
    { key: '文件名', value: file.name },
    { key: '大小', value: `${bytes.length} 字节` },
    { key: '布局', value: qqLayout ? 'QQ 布局（页前有 1024 字节私有头）' : '标准 SQLite 布局' },
    { key: '页起始偏移', value: String(pageOffset) },
    { key: '文件头 16 字节', value: hex(header) },
    { key: '可打印形式', value: ascii(header) },
    { key: 'salt（前 16 字节）', value: `${hex(salt)}${printable ? `（"${ascii(salt)}"）` : ''}` },
    {
      key: '下一步',
      value: qqLayout
        ? '使用固定预登录密钥 LOGIN_DB_KEY 调 testDatabaseKey 探测页 / KDF HMAC 算法后，用 decryptLoginDb 读取账号列表'
        : '这份已经是明文库，任何 SQLite 工具都能直接打开',
    },
  ];
}
</script>
