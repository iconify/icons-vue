<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/tzy7zk6ir.css';
import '../../css/h/h5076b9en.css';
import '../../css/j/jd3xtjbcr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tzy7zk6ir"/><path class="h5076b9en"/><path class="jd3xtjbcr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:device-message-bold" /></template>
