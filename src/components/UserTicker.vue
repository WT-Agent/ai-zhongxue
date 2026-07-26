<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  {
    "text": "用户 138****5500 得到了高考物理电磁感应大题满分模板"
  },
  {
    "text": "用户 188****2211 获得了中考二次函数与动点压轴题解析"
  },
  {
    "text": "用户 131****4499 完成了高中化学平衡移动易错点整理"
  },
  {
    "text": "用户 153****7722 生成了高考百日冲刺全科时间分配表"
  },
  {
    "text": "用户 177****1133 取得了考前缓解焦虑呼吸放松 SOP"
  }
]);
</script>
