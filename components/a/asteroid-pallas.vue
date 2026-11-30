<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hqa42_btf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hqa42_btf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:asteroid-pallas" /></template>
