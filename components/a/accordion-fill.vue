<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mvjpb6ljm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="mvjpb6ljm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:accordion-fill" /></template>
