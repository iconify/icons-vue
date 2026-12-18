<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lrf9-14do.css';
import '../../css/f/fpl-6y6ad.css';
import '../../css/a/a3wqs5bwn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lrf9-14do"/><circle class="fpl-6y6ad"/><rect class="a3wqs5bwn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:shapes" /></template>
