<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/on9zpabtw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="on9zpabtw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:color-wheel" /></template>
