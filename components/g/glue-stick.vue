<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a1tg7hvhm.css';
import '../../css/i/i--ndoboe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a1tg7hvhm"/><path class="i--ndoboe"/><line x1="6.343" x2="11.293" y1="12.957" y2="17.907"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:glue-stick" /></template>
