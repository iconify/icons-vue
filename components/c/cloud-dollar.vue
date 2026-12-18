<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/ba57e9bwk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ba57e9bwk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-dollar" /></template>
