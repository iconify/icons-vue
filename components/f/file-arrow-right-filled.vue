<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ie-tx7sym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ie-tx7sym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:file-arrow-right-filled" /></template>
