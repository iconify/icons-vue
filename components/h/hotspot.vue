<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/k5cuun4bu.css';
import '../../css/o/o5__hii-l.css';
import '../../css/k/kqif1gbrr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="k5cuun4bu"/><circle class="o5__hii-l"/><path class="kqif1gbrr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hotspot" /></template>
