<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/aew6eellw.css';
import '../../css/o/oqdvbnbav.css';
import '../../css/h/h3nzbxbbp.css';
import '../../css/g/gflairbtv.css';
import '../../css/m/m5a5tobhk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="aew6eellw"/><path class="oqdvbnbav"/><path class="aew6eellw"/><path class="h3nzbxbbp"/><path class="gflairbtv"/><path class="m5a5tobhk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cctv-duotone" /></template>
