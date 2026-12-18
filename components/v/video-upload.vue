<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vmx540bqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vmx540bqs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:video-upload" /></template>
