<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/aehrlhbbr.css';
import '../../css/j/j0kdbt7kg.css';
import '../../css/o/ow3a-bfpf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="aehrlhbbr"/><path class="j0kdbt7kg"/><path class="ow3a-bfpf"/><path class="aehrlhbbr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mirror-rectangular-duotone" /></template>
