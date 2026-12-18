<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wz8jvdb5b.css';
import '../../css/u/u-y4ircwe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wz8jvdb5b"/><path class="u-y4ircwe"/><line x1="17.75" x2="17.75" y1="15" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:houseboat" /></template>
