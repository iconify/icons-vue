<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/unui--1ms.css';
import '../../css/a/acu6i3m9b.css';
import '../../css/a/am7e-zb7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="unui--1ms"/><line x1="11.5" x2="17" y1="7.5" y2="7.5"/><line x1="11.5" x2="17" y1="11" y2="11"/><path class="acu6i3m9b"/><path class="am7e-zb7u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:assignment-clock" /></template>
