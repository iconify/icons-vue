<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4.75" x2="15.75" y1="4" y2="4"/><line x1="10.25" x2="10.25" y1="4" y2="17"/><line x1="13.75" x2="19.25" y1="7.5" y2="7.5"/><line x1="13.75" x2="13.75" y1="7.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:text-shadow" /></template>
