<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h32qixbit.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h32qixbit"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:facebook-bold" /></template>
