<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a58x_7bqt.css';
import '../../css/x/x3b1tsepz.css';
import '../../css/l/lr02_ebwb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="a58x_7bqt"/><path class="x3b1tsepz"/><path class="lr02_ebwb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:tree-filled" /></template>
