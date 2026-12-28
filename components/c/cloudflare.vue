<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fwsxe8b3f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<path class="fwsxe8b3f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="material-icon-theme:cloudflare" /></template>
