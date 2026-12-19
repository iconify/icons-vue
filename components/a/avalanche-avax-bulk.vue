<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/sil_sccxq.css';
import '../../css/y/yidd6ybob.css';
import '../../css/a/ap2ilbblh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sil_sccxq"/><path class="yidd6ybob"/><path class="ap2ilbblh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:avalanche-avax-bulk" /></template>
