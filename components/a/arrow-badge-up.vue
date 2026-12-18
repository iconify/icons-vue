<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m3jlwlm2c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m3jlwlm2c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-badge-up" /></template>
