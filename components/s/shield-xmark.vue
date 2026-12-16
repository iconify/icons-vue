<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/llgvzry_x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="llgvzry_x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:shield-xmark" /></template>
