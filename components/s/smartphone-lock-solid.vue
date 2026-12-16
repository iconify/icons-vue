<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vi383rbaw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vi383rbaw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:smartphone-lock-solid" /></template>
