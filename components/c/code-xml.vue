<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gy81c_bze.css';
import '../../css/s/sxdqr3bbx.css';
import '../../css/e/e4h2q8xzs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gy81c_bze"/><path class="sxdqr3bbx"/><path class="e4h2q8xzs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:code-xml" /></template>
