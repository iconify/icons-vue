<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hf_npacsr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hf_npacsr wm-k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:shrimp-solid" /></template>
