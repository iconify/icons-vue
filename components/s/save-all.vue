<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/t/t7kd2x66e.css';
import '../../css/v/ve35zj56s.css';
import '../../css/y/yvj3x2b3f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="t7kd2x66e"/><path class="ve35zj56s"/><path class="yvj3x2b3f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:save-all" /></template>
