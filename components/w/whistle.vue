<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fq357qdej.css';
import '../../css/w/w_sufdbzy.css';
import '../../css/s/stz2ey6cy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fq357qdej"/><circle class="w_sufdbzy"/><circle class="stz2ey6cy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:whistle" /></template>
