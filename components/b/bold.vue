<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nnqu9lbeq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nnqu9lbeq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bold" /></template>
