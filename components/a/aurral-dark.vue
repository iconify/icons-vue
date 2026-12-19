<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z6jp1p40x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="z6jp1p40x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:aurral-dark" /></template>
