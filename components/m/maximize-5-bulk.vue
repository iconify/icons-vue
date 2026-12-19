<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/loq_zpb4n.css';
import '../../css/n/n4kvwgnll.css';
import '../../css/k/kh6tu1bzl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="loq_zpb4n"/><path class="n4kvwgnll"/><path class="kh6tu1bzl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:maximize-5-bulk" /></template>
