<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lrwkgsbgk.css';
import '../../css/a/ac6metorv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lrwkgsbgk"/><path class="ac6metorv"/><line x1="6.5" x2="11" y1="11.5" y2="11.5"/><line x1="6.5" x2="14.5" y1="15" y2="15"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:flashcards" /></template>
