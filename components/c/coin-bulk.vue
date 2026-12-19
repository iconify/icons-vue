<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/coyo_d80e.css';
import '../../css/q/q-1_qub4r.css';
import '../../css/u/up2wugy9l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="coyo_d80e"/><path class="q-1_qub4r"/><path class="up2wugy9l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:coin-bulk" /></template>
