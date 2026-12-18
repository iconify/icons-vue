<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zixsc8b0q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zixsc8b0q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:paw-search" /></template>
