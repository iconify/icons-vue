<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lldabsb3y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lldabsb3y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:scan-exclamation-mark" /></template>
