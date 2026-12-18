<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x0cmfcb0b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x0cmfcb0b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:t-shirt" /></template>
