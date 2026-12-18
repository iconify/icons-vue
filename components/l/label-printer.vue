<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/adnlp8-cy.css';
import '../../css/g/ghcgxl93r.css';
import '../../css/u/umzom8b6d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="adnlp8-cy"/><rect class="ghcgxl93r"/><line x1="8.5" x2="15.5" y1="17.5" y2="17.5"/><path class="umzom8b6d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:label-printer" /></template>
