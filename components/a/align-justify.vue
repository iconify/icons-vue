<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="20" y1="6" y2="6"/><line x1="4" x2="20" y1="10" y2="10"/><line x1="4" x2="20" y1="14" y2="14"/><line x1="4" x2="12" y1="18" y2="18"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:align-justify" /></template>
