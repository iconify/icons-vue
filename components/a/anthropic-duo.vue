<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p90pa-l-f.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t4gobb86i.css';
import '../../css/q/qbeah7bvh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p90pa-l-f secondary"/><g class="dt0cm9dhy primary"><path class="t4gobb86i"/><path class="qbeah7bvh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:anthropic-duo" /></template>
