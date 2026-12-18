<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r-bwsccil.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r-bwsccil"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:search-check" /></template>
