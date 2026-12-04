<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d7l3vub1z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="d7l3vub1z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:hostinger-dark" /></template>
