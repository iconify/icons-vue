<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/u1j1robpz.css';
import '../../css/l/lfgv5wp5z.css';
import '../../css/z/zjc1hef7l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u1j1robpz"/><path class="lfgv5wp5z"/><path class="zjc1hef7l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receipt-minus-bulk" /></template>
