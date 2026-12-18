<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="13.5" y1="4.5" y2="4.5"/><line x1="7.5" x2="13.5" y1="9.5" y2="9.5"/><line x1="3.5" x2="13.5" y1="14.5" y2="14.5"/><line x1="7.5" x2="13.5" y1="19.5" y2="19.5"/><line x1="17.5" x2="20.5" y1="4.5" y2="4.5"/><line x1="17.5" x2="20.5" y1="9.5" y2="9.5"/><line x1="17.5" x2="20.5" y1="14.5" y2="14.5"/><line x1="17.5" x2="20.5" y1="19.5" y2="19.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:table-of-contents" /></template>
