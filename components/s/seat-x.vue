<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rs_n8nh_x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rs_n8nh_x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:seat-x" /></template>
