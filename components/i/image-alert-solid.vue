<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wnw8ekblq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wnw8ekblq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:image-alert-solid" /></template>
