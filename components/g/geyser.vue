<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r-nk40bxu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r-nk40bxu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:geyser" /></template>
