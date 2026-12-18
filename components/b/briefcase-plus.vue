<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xf-xrg3dy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xf-xrg3dy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:briefcase-plus" /></template>
