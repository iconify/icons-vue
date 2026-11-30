<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o9f4k62_x.css';
import '../../css/s/s4io2fpql.css';
import '../../css/k/kdd0ltbfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o9f4k62_x"/><path class="s4io2fpql"/><path class="kdd0ltbfg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rotate-cw-square" /></template>
