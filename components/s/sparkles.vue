<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xt3_t0bns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xt3_t0bns"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:sparkles" /></template>
