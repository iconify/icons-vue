<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/ved0b3poj.css';
import '../../css/i/iw9nl9xcm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ved0b3poj"/><line x1="12.5" x2="20.5" y1="6.5" y2="6.5"/><path class="iw9nl9xcm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:play-queue-plus" /></template>
