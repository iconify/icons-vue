<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ks6-fh81z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ks6-fh81z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:b4x-logo" /></template>
