<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z9wcsrcug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k z9wcsrcug"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shankh-solid" /></template>
