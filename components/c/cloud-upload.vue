<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r6li2-bdz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r6li2-bdz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-upload" /></template>
