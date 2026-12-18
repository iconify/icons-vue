<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a3f-1fbkd.css';
import '../../css/d/do6mstbdq.css';
import '../../css/f/fc4ii539j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a3f-1fbkd"/><circle class="do6mstbdq"/><circle class="fc4ii539j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:thought-bubble" /></template>
