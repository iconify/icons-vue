<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xbh8agc3x.css';
import '../../css/p/pbzeq4b1a.css';
import '../../css/e/e38t2ub2y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xbh8agc3x"/><path class="xbh8agc3x"/><path class="pbzeq4b1a"/><path class="e38t2ub2y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:feather-duotone" /></template>
