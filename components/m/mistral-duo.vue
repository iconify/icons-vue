<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ll4na7bwl.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/thgewmjtq.css';
import '../../css/t/ttcty6ibk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ll4na7bwl secondary"/><g class="dt0cm9dhy primary"><path class="thgewmjtq"/><path class="ttcty6ibk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:mistral-duo" /></template>
