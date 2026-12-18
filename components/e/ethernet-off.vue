<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uz8t0yiof.css';
import '../../css/u/utxmjkb5k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uz8t0yiof"/><path class="utxmjkb5k"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ethernet-off" /></template>
