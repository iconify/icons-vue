<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gqo9sr7fl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gqo9sr7fl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:camera-selfie-filled" /></template>
