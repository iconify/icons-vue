<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tr0irgbmz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tr0irgbmz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:full-screen" /></template>
