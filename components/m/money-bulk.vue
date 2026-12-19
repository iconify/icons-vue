<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/p6ru9_b2b.css';
import '../../css/p/pt6eikbjg.css';
import '../../css/l/lrp0lacld.css';
import '../../css/j/j95mdjblc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p6ru9_b2b"/><path class="pt6eikbjg"/><path class="lrp0lacld"/><path class="j95mdjblc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:money-bulk" /></template>
