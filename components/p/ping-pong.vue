<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/f/fqwbxoptz.css';
import '../../css/l/le2016bne.css';
import '../../css/d/dadc4ztob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fqwbxoptz"/><path class="le2016bne"/><path class="dadc4ztob"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:ping-pong" /></template>
