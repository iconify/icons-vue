<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/igz_o1b1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="igz_o1b1r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-badge-left" /></template>
