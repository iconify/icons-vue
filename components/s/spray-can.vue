<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g8fb0scui.css';
import '../../css/t/tvax7rbba.css';
import '../../css/b/bd2ta-ytr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g8fb0scui"/><path class="tvax7rbba wm-a"/><path class="bd2ta-ytr wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:spray-can" /></template>
