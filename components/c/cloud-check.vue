<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/umi2krbez.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="umi2krbez"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-check" /></template>
