<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ohp7qnb_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ohp7qnb_n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bell-plus" /></template>
