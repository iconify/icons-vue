<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h01tyzbfu.css';
import '../../css/p/p6yjiy36t.css';
import '../../css/i/ijylvswcp.css';
import '../../css/y/yp5xnndwa.css';
import '../../css/m/mf45v8srg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="p6yjiy36t"/><path class="ijylvswcp"/><path class="yp5xnndwa"/><path class="mf45v8srg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:home-wifi" /></template>
