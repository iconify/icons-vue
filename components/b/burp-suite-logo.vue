<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rucofl5sl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rucofl5sl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:burp-suite-logo" /></template>
