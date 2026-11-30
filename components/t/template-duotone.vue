<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/tdsdo0bzn.css';
import '../../css/y/y_w5x4jkz.css';
import '../../css/w/w8r8t-got.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="tdsdo0bzn"/><path class="y_w5x4jkz"/><path class="w8r8t-got"/><path class="tdsdo0bzn"/><path class="y_w5x4jkz"/><path class="w8r8t-got"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:template-duotone" /></template>
