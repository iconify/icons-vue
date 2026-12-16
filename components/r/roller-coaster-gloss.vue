<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ai11txtit.css';
import '../../css/f/f28yf0gtl.css';
import '../../css/p/p6h7xdtof.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ai11txtit wm-k"/><path class="f28yf0gtl wm-k"/><path class="p6h7xdtof wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:roller-coaster-gloss" /></template>
