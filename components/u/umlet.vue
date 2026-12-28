<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uj9kqub1y.css';
import '../../css/r/r4sbomyry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<circle class="uj9kqub1y"/><path class="r4sbomyry"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-icon-theme:umlet" /></template>
