<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vsz-o8bnv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vsz-o8bnv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:diamond-ring" /></template>
