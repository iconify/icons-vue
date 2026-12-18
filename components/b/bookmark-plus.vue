<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rsmsorbin.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rsmsorbin"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bookmark-plus" /></template>
