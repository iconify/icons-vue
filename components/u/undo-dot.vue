<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d7_idmhbt.css';
import '../../css/y/ytn63gonz.css';
import '../../css/o/o5bhkgbjf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d7_idmhbt"/><path class="ytn63gonz"/><path class="o5bhkgbjf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:undo-dot" /></template>
