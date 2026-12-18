<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pvbrnmbyc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pvbrnmbyc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:heart-plus" /></template>
