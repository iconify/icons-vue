<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nnio_lb-u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nnio_lb-u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:user-round-stethoscope-filled" /></template>
