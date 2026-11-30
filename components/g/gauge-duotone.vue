<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qsm-6nbcn.css';
import '../../css/q/qfv77qbiz.css';
import '../../css/x/xlq4e9ggw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qsm-6nbcn"/><path class="qfv77qbiz"/><path class="xlq4e9ggw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gauge-duotone" /></template>
