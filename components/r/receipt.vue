<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k9-o6p7cv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k9-o6p7cv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:receipt" /></template>
