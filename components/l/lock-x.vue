<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e6b0ll64b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e6b0ll64b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lock-x" /></template>
