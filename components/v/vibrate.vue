<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o8es4acng.css';
import '../../css/a/an-gm5b8o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="o8es4acng"/><line x1="10.75" x2="13.25" y1="17.25" y2="17.25"/><path class="an-gm5b8o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:vibrate" /></template>
