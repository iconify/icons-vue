<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/uszt9v5qa.css';
import '../../css/j/j1a2c8bwj.css';
import '../../css/d/dhjxaem7f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="uszt9v5qa"/><path class="j1a2c8bwj"/><path class="dhjxaem7f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:case-upper" /></template>
