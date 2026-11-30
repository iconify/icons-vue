<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o1v1n8bqs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o1v1n8bqs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:helix-logo-filled" /></template>
