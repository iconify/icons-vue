<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dm4w-obyf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dm4w-obyf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:red-hat-open-shift-logo" /></template>
