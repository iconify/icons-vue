<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/mai1bmbvh.css';
import '../../css/i/ip2rkacvw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="mai1bmbvh"/><path class="ip2rkacvw"/><line x1="7.25" x2="5.75" y1="18.75" y2="20.5"/><line x1="16.75" x2="18.25" y1="18.75" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:alarm-snooze" /></template>
