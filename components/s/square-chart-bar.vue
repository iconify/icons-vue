<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zl2kmn-cg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zl2kmn-cg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chart-bar" /></template>
