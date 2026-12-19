<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vsbu27bhu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vsbu27bhu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:indent-increase" /></template>
