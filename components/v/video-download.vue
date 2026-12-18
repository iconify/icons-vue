<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v613j_-ef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v613j_-ef"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:video-download" /></template>
