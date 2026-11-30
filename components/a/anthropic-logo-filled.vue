<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lonv6mbjj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lonv6mbjj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:anthropic-logo-filled" /></template>
