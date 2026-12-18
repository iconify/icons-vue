<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jtv57obgd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jtv57obgd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:treasure-map" /></template>
