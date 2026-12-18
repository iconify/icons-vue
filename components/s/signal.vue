<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="5.25" x2="5.25" y1="19.5" y2="15.5"/><line x1="9.75" x2="9.75" y1="19.5" y2="12"/><line x1="14.25" x2="14.25" y1="19.5" y2="8.5"/><line x1="18.75" x2="18.75" y1="19.5" y2="5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:signal" /></template>
