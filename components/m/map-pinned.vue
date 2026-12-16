<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g-g9tgyve.css';
import '../../css/b/btpssibvm.css';
import '../../css/v/vi3lb2qzp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g-g9tgyve"/><path class="btpssibvm wm-a"/><path class="vi3lb2qzp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:map-pinned" /></template>
