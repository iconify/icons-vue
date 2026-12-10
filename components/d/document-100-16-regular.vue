<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="yuvqrxbeb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:document-100-16-regular" /></template>
<style>
.yuvqrxbeb {
  fill: currentColor;
  d: path("M1.77 10.26c.224-.294.573-.265.725-.224a.74.74 0 0 1 .307.168c.1.094.198.247.198.45V14.5a.5.5 0 0 1-1 0v-3.042a3.5 3.5 0 0 1-.793.497a.5.5 0 0 1-.414-.91c.467-.213.78-.524.977-.784M5.5 10A1.5 1.5 0 0 1 7 11.5v2a1.5 1.5 0 0 1-3 0v-2A1.5 1.5 0 0 1 5.5 10m4 0a1.5 1.5 0 0 1 1.5 1.5v2a1.5 1.5 0 0 1-3 0v-2A1.5 1.5 0 0 1 9.5 10m.086-9a1.5 1.5 0 0 1 1.06.44l2.915 2.914A1.5 1.5 0 0 1 14 5.414V13a2 2 0 0 1-2 2h-.504c.22-.291.379-.63.454-1H12a1 1 0 0 0 1-1V6h-2.5A1.5 1.5 0 0 1 9 4.5V2H6a1 1 0 0 0-1 1v6.05c-.37.075-.709.235-1 .454V3a2 2 0 0 1 2-2zM5.5 11a.5.5 0 0 0-.5.5v2a.5.5 0 0 0 1 0v-2a.5.5 0 0 0-.5-.5m4 0a.5.5 0 0 0-.5.5v2a.5.5 0 0 0 1 0v-2a.5.5 0 0 0-.5-.5m.5-6.5a.5.5 0 0 0 .5.5h2.293L10 2.207z");
}

</style>
