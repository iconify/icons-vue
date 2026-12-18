<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u8lwpe52c.css';
import '../../css/o/o0vbl7beb.css';
import '../../css/w/w2y3l21tj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u8lwpe52c"/><circle class="o0vbl7beb"/><path class="w2y3l21tj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bird" /></template>
