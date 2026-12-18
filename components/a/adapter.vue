<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jwwlqabub.css';
import '../../css/p/p0ae-1blu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jwwlqabub"/><rect class="p0ae-1blu"/><line x1="10.25" x2="10.25" y1="10.5" y2="13.5"/><line x1="13.75" x2="13.75" y1="10.5" y2="13.5"/><line x1="17" x2="21.25" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:adapter" /></template>
