<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uf40zaccm.css';
import '../../css/p/p5pjko9fx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="uf40zaccm"/><line x1="6.75" x2="6.75" y1="12" y2="20.5"/><rect class="p5pjko9fx"/><line x1="11.25" x2="21.25" y1="16.5" y2="16.5"/><line x1="13" x2="13" y1="16.5" y2="20.5"/><line x1="19.5" x2="19.5" y1="16.5" y2="20.5"/><line x1="14.25" x2="14.25" y1="13.75" y2="16.5"/><line x1="18.25" x2="18.25" y1="13.75" y2="16.5"/><line x1="2.75" x2="10" y1="20.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:park" /></template>
