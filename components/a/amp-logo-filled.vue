<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/irelrp9yf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="irelrp9yf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:amp-logo-filled" /></template>
