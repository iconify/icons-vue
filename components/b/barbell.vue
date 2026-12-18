<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/ebpe_ebhu.css';
import '../../css/m/muax-nhca.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ebpe_ebhu"/><rect class="muax-nhca"/><line x1="2.75" x2="5" y1="12" y2="12"/><line x1="8.5" x2="15.5" y1="12" y2="12"/><line x1="19" x2="21.25" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:barbell" /></template>
