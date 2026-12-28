<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/ve36z2ozl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ve36z2ozl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:mausbot-dark" /></template>
