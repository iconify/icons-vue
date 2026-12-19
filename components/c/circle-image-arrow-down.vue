<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/spn08j86h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="spn08j86h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-image-arrow-down" /></template>
