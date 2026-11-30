<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m-bv9rpyw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m-bv9rpyw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:esbuild-logo" /></template>
