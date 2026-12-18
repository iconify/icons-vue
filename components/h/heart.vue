<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ed165l5mo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ed165l5mo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:heart" /></template>
