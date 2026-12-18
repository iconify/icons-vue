<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g1dny5bdr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g1dny5bdr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:paint-bucket" /></template>
