<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nt8yfdcup.css';
import '../../css/t/ta9i2vbpb.css';
import '../../css/e/ej77kibhc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nt8yfdcup"/><path class="ta9i2vbpb"/><path class="ej77kibhc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:slipper" /></template>
