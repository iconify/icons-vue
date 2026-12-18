<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w8442yv_w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w8442yv_w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-settings" /></template>
