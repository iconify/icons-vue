<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ebc5awboz.css';
import '../../css/p/pvqwkqy5w.css';
import '../../css/t/t9ihiokob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ebc5awboz"/><path class="pvqwkqy5w"/><path class="t9ihiokob"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:slider-vertical-bulk" /></template>
