<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u32k6rn8z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u32k6rn8z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rstudio-ide-logo-filled" /></template>
