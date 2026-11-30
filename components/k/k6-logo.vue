<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yli8q7b9e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yli8q7b9e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:k6-logo" /></template>
