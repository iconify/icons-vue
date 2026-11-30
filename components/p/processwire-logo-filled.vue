<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mbmt_p0yd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mbmt_p0yd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:processwire-logo-filled" /></template>
