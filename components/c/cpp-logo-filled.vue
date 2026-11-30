<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hl1k4jhco.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hl1k4jhco"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:cpp-logo-filled" /></template>
