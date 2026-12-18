<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gedz46bjy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gedz46bjy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:beans" /></template>
