<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/oht4vxbji.css';
import '../../css/x/xlsmkfbjl.css';
import '../../css/y/ylp01-7yc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="oht4vxbji"/><path class="xlsmkfbjl"/><path class="ylp01-7yc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:receipt-outline" /></template>
