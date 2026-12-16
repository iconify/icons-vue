<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y976l0bla.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k y976l0bla"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:bamboo-solid" /></template>
