<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/jpzr0ob4k.css';
import '../../css/t/tnteunbbr.css';
import '../../css/g/gkbnwz1wa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jpzr0ob4k"/><path class="tnteunbbr"/><path class="gkbnwz1wa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:auto-brightness-bulk" /></template>
