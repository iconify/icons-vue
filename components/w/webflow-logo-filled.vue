<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vpmiammtl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vpmiammtl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:webflow-logo-filled" /></template>
