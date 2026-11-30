<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bsov2kb9t.css';
import '../../css/v/vbp9e9bha.css';
import '../../css/k/k6ivkqbcb.css';
import '../../css/o/okp7pp4nk.css';
import '../../css/e/e68h271iz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="bsov2kb9t"/><path class="vbp9e9bha"/><path class="k6ivkqbcb"/><path class="okp7pp4nk"/><path class="e68h271iz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:house-plus-duotone" /></template>
