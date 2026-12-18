<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pr52f_b5y.css';
import '../../css/m/mq22y7b2y.css';
import '../../css/z/zhisadloh.css';
import '../../css/t/twp1s7nwg.css';
import '../../css/d/djzt41beo.css';
import '../../css/j/jl0hhqbwi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="pr52f_b5y"><path class="mq22y7b2y"/><path class="zhisadloh"/><path class="twp1s7nwg"/><path class="djzt41beo"/><path class="jl0hhqbwi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:message-square-new" /></template>
