<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/r/rmkw_ighx.css';
import '../../css/c/cqxhgpblw.css';
import '../../css/g/grga3g8ri.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="rmkw_ighx"/><path class="cqxhgpblw"/><path class="grga3g8ri"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:football-helmet-duotone" /></template>
