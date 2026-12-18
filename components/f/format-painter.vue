<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dwuxjkbqe.css';
import '../../css/n/nhuwnqb4c.css';
import '../../css/q/qxdcwkboq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dwuxjkbqe"/><path class="nhuwnqb4c"/><rect class="qxdcwkboq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:format-painter" /></template>
