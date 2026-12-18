<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zslzwissw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zslzwissw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:filter-search" /></template>
