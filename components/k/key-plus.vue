<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rlt5kubad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rlt5kubad"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:key-plus" /></template>
