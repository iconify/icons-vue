<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/db-rr8mzc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="db-rr8mzc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cpp-logo" /></template>
