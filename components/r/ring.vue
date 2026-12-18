<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zovzk0b9k.css';
import '../../css/b/b226m6b-r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="zovzk0b9k"/><path class="b226m6b-r"/><line x1="7.5" x2="16.5" y1="6" y2="6"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ring" /></template>
