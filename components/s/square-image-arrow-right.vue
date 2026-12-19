<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l_sah7tow.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l_sah7tow"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-image-arrow-right" /></template>
