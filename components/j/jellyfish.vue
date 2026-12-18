<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m6vdg_ryr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m6vdg_ryr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:jellyfish" /></template>
