<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dbryolfau.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="dbryolfau"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:section-sign-light" /></template>
