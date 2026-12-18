<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/afmpz2blu.css';
import '../../css/e/e6rbn3bdd.css';
import '../../css/n/n6wyu0tms.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="afmpz2blu"/><circle class="e6rbn3bdd"/><path class="n6wyu0tms"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:seahorse" /></template>
