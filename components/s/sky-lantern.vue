<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qvx7h2bge.css';
import '../../css/o/oonh-2pes.css';
import '../../css/p/pnvy799nu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qvx7h2bge wm-k"/><path class="oonh-2pes wm-a"/><path class="pnvy799nu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:sky-lantern" /></template>
