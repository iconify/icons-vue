<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cir84wb_f.css';
import '../../css/l/llcddxb8h.css';
import '../../css/u/urv8rrysa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cir84wb_f"/><path class="llcddxb8h"/><path class="urv8rrysa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:archive-slash-outline" /></template>
