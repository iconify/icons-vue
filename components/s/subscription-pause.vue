<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/v7cgb6bbp.css';
import '../../css/s/s3uyqvb6m.css';
import '../../css/y/y15mhcd6g.css';
import '../../css/p/p64einmak.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v7cgb6bbp"/><path class="s3uyqvb6m"/><path class="y15mhcd6g"/><line x1="12" x2="12" y1="7" y2="8.5"/><path class="p64einmak"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:subscription-pause" /></template>
