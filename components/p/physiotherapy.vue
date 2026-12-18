<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kht1u6b6m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kht1u6b6m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:physiotherapy" /></template>
