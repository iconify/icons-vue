<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mlbum6iih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mlbum6iih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:filter-check" /></template>
