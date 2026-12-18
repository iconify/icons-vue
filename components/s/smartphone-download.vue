<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dhv_nobqw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dhv_nobqw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:smartphone-download" /></template>
