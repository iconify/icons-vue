<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lr3eng_2l.css';
import '../../css/g/gl30gdc6t.css';
import '../../css/k/kmu9wdl4p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lr3eng_2l"/><circle class="gl30gdc6t"/><path class="kmu9wdl4p"/><line x1="16" x2="16" y1="15" y2="19.35"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:parrot" /></template>
