<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w76f7jb3f.css';
import '../../css/m/mjrk--9jt.css';
import '../../css/h/hk4_ptb-x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w76f7jb3f"/><line x1="2.75" x2="18.25" y1="10.5" y2="10.5"/><path class="mjrk--9jt"/><circle class="hk4_ptb-x"/><line x1="14.85" x2="20.15" y1="14.85" y2="20.15"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:geo-block" /></template>
