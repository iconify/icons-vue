<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/x/x8mbxfb0j.css';
import '../../css/d/date3hn8d.css';
import '../../css/p/p084yna5d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="x8mbxfb0j"/><path class="date3hn8d"/><path class="p084yna5d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:flask-conical" /></template>
