<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/asxa1kb_x.css';
import '../../css/n/nxdw5zbyo.css';
import '../../css/s/s2cxdbbzo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="asxa1kb_x"/><path class="nxdw5zbyo"/><path class="s2cxdbbzo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:settings-bold" /></template>
