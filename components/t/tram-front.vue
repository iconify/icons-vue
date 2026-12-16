<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s9vd714kd.css';
import '../../css/g/g3_sqacnf.css';
import '../../css/l/l0t279b3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s9vd714kd"/><path class="g3_sqacnf wm-a"/><path class="l0t279b3q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tram-front" /></template>
