<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m2bs5obef.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m2bs5obef"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:rectangle-vertical-arrow-down" /></template>
