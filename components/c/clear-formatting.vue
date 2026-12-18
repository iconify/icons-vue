<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hmvicvbot.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hmvicvbot"/><line x1="10" x2="10" y1="4.5" y2="19.5"/><line x1="15" x2="20" y1="15" y2="20"/><line x1="20" x2="15" y1="15" y2="20"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:clear-formatting" /></template>
