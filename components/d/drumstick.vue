<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h_kvc8ban.css';
import '../../css/o/orlcj5b_i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h_kvc8ban"/><line x1="9" x2="6.35" y1="15" y2="17.65"/><path class="orlcj5b_i"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:drumstick" /></template>
