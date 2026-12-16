<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y8u4_r4ut.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y8u4_r4ut"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-heart-gloss" /></template>
