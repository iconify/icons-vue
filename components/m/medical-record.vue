<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tqpszjnlt.css';
import '../../css/l/l8ndombhn.css';
import '../../css/y/yza3u6b3g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tqpszjnlt"/><rect class="l8ndombhn"/><path class="yza3u6b3g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:medical-record" /></template>
