<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m6v7npb_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m6v7npb_n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:layers-minus" /></template>
