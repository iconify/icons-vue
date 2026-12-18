<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/g38_2iz2i.css';
import '../../css/a/a5ka7xbbt.css';
import '../../css/v/vzyywyb7q.css';
import '../../css/e/eli7scc1e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="g38_2iz2i"/><line x1="9" x2="15" y1="16.5" y2="16.5"/><circle class="a5ka7xbbt"/><circle class="vzyywyb7q"/><path class="eli7scc1e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pickup-truck" /></template>
