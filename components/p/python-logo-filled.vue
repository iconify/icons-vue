<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r6_5t4rrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r6_5t4rrn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:python-logo-filled" /></template>
