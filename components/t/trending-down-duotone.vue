<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/l8ghmpjoq.css';
import '../../css/a/astq7o5ja.css';
import '../../css/a/acontm-2q.css';
import '../../css/s/satbe420g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="l8ghmpjoq"/><path class="astq7o5ja"/><path class="acontm-2q"/><path class="satbe420g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:trending-down-duotone" /></template>
