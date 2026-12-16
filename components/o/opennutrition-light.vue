<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nxr1921gx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="nxr1921gx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:opennutrition-light" /></template>
