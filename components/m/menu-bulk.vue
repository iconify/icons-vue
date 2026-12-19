<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c1gmvpbxq.css';
import '../../css/s/sygcq2bsk.css';
import '../../css/i/inohkecgz.css';
import '../../css/d/d3u1xu73l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c1gmvpbxq"/><path class="sygcq2bsk"/><path class="inohkecgz"/><path class="d3u1xu73l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:menu-bulk" /></template>
