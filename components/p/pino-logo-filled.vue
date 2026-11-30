<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w5g80735v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w5g80735v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pino-logo-filled" /></template>
