<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e028j4bym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="e028j4bym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:bluecat-networks-dark" /></template>
