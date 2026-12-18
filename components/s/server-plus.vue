<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/al8mucqsy.css';
import '../../css/a/aee-oz2at.css';
import '../../css/j/j9dbowghp.css';
import '../../css/s/s9d8c4bsj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="al8mucqsy"/><path class="aee-oz2at"/><line x1="6.5" x2="10" y1="6.5" y2="6.5"/><circle class="j9dbowghp"/><line x1="6.5" x2="10" y1="17.5" y2="17.5"/><path class="s9d8c4bsj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:server-plus" /></template>
