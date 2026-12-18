<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w70qqt9ud.css';
import '../../css/a/au-0zjd_v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w70qqt9ud"/><line x1="3" x2="8.5" y1="14.5" y2="14.5"/><rect class="au-0zjd_v"/><line x1="15.5" x2="21" y1="14.5" y2="14.5"/><line x1="3" x2="21" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:submarine-cable" /></template>
