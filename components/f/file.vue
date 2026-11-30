<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m4ean_buv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m4ean_buv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:file" /></template>
