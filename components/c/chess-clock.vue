<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dlsndcz2m.css';
import '../../css/a/arplw2bob.css';
import '../../css/c/cx9icivpi.css';
import '../../css/l/liwjcsbgv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dlsndcz2m"/><circle class="arplw2bob"/><circle class="cx9icivpi"/><path class="liwjcsbgv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chess-clock" /></template>
