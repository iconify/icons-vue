<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u2o7_maof.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u2o7_maof"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-corner-chevron-up-down" /></template>
