<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/a03-bpbht.css';
import '../../css/g/grpzuwbzc.css';
import '../../css/n/ndy6jcfbf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a03-bpbht"/><path class="grpzuwbzc"/><path class="ndy6jcfbf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:triangle-bold" /></template>
