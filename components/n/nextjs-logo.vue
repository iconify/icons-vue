<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ldumf-bcd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ldumf-bcd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nextjs-logo" /></template>
