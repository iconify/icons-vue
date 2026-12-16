<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cn1mqpi2v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cn1mqpi2v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:contact-round-solid" /></template>
