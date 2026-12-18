<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n0tal_bdg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n0tal_bdg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:skis" /></template>
