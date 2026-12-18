<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rfmrssbbf.css';
import '../../css/p/p96x_c7ow.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rfmrssbbf"/><path clip-rule="evenodd" class="p96x_c7ow"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:briefcase-job-duo-solid" /></template>
