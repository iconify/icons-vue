<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yxgw6d1_c.css';
import '../../css/s/sfryzzoev.css';
import '../../css/s/sqh3c50mp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yxgw6d1_c"/><path class="sfryzzoev wm-a"/><path class="sqh3c50mp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:wallet-minimal-duo" /></template>
