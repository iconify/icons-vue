<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dkoj9uk9t.css';
import '../../css/o/olxpkrbch.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="dkoj9uk9t"/><line x1="7" x2="17" y1="9.5" y2="20.5"/><line x1="17" x2="7" y1="9.5" y2="20.5"/><path class="olxpkrbch"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ironing-board" /></template>
