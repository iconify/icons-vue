<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ef-x652lf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ef-x652lf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:contabo-logo" /></template>
