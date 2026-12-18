<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/psx4j0iry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="18.25" x2="17.5" y1="18.25" y2="17.5"/><line x1="14.75" x2="13.75" y1="14.75" y2="13.75"/><line x1="10.75" x2="6" y1="10.75" y2="6"/><path class="psx4j0iry"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-dashed-up-left" /></template>
