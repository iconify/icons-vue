<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zu602qb5n.css';
import '../../css/q/qm7gfnbkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zu602qb5n"/><line x1="3.5" x2="20.5" y1="8.5" y2="8.5"/><path class="qm7gfnbkz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:diaper" /></template>
