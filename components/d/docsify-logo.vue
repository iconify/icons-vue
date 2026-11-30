<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kzq5_hbbv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kzq5_hbbv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:docsify-logo" /></template>
