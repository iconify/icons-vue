<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zln4qwbxe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zln4qwbxe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:alpha" /></template>
