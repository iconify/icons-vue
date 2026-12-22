<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ux-lr511k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ux-lr511k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:myanonamouse-light" /></template>
