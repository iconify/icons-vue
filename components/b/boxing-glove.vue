<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qmzdmrblv.css';
import '../../css/t/tvuastx4i.css';
import '../../css/n/nha_9bc7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qmzdmrblv"/><path class="tvuastx4i wm-a"/><rect class="nha_9bc7l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:boxing-glove" /></template>
