<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u1798kbvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u1798kbvz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:simple-analytics-logo-filled" /></template>
