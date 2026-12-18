<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/s3emqz4kb.css';
import '../../css/j/japflxbfc.css';
import '../../css/w/w595rcb-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="s3emqz4kb"/><line x1="6" x2="18" y1="6" y2="6"/><line x1="6" x2="18" y1="9" y2="9"/><path class="japflxbfc"/><circle class="w595rcb-u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:piston" /></template>
