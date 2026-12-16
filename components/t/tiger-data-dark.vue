<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yk_67zbda.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="yk_67zbda"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:tiger-data-dark" /></template>
