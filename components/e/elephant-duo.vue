<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/n56wtlbrp.css';
import '../../css/n/nh27yvbeu.css';
import '../../css/y/yy6dr2b9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="n56wtlbrp"/><path class="nh27yvbeu wm-a"/><path class="yy6dr2b9g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:elephant-duo" /></template>
