<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h01tyzbfu.css';
import '../../css/c/cyn6e0b4h.css';
import '../../css/k/kshugnb0t.css';
import '../../css/q/q7j0vmh9z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="cyn6e0b4h"/><path class="kshugnb0t"/><path class="q7j0vmh9z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:info-square" /></template>
