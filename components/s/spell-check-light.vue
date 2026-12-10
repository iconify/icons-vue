<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fpo25zbyn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="fpo25zbyn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:spell-check-light" /></template>
