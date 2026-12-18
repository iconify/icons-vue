<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ke2ar3iei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ke2ar3iei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pointer-grab" /></template>
