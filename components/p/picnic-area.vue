<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4.5" x2="19.5" y1="8" y2="8"/><line x1="3.5" x2="20.5" y1="13" y2="13"/><line x1="9" x2="6" y1="8" y2="20.5"/><line x1="15" x2="18" y1="8" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:picnic-area" /></template>
