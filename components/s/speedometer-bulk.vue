<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/k43y7ufbx.css';
import '../../css/g/guvhqpbuj.css';
import '../../css/z/zmlzw0nov.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="k43y7ufbx"/><path class="guvhqpbuj"/><path class="zmlzw0nov"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:speedometer-bulk" /></template>
