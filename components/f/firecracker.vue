<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o9e1v-byc.css';
import '../../css/a/a2s4wab1x.css';
import '../../css/n/n8e74ibbd.css';
import '../../css/u/u8smx-bwj.css';
import '../../css/b/bya2orbdi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o9e1v-byc wm-k"/><ellipse class="a2s4wab1x wm-k"/><path class="n8e74ibbd"/><path class="u8smx-bwj wm-a"/><path class="bya2orbdi wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:firecracker" /></template>
