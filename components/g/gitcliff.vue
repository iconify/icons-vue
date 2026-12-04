<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mydhs-baa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mydhs-baa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:gitcliff" /></template>
