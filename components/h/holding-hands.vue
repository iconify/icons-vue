<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/unt8_q5bx.css';
import '../../css/h/hdqvelbsp.css';
import '../../css/f/f7i5tebka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="unt8_q5bx"/><circle class="hdqvelbsp"/><path class="f7i5tebka"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:holding-hands" /></template>
