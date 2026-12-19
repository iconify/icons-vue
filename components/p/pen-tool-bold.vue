<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r422giyxl.css';
import '../../css/e/ej9y5sbgv.css';
import '../../css/o/olmd-obfb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r422giyxl"/><path class="ej9y5sbgv"/><path class="olmd-obfb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:pen-tool-bold" /></template>
