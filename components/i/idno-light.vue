<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z2w5ae64m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="z2w5ae64m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:idno-light" /></template>
