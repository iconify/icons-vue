<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/frpix1bha.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="frpix1bha"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codefactor-logo" /></template>
