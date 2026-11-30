<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zrhf_kbjh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zrhf_kbjh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:point-part-of-fortune" /></template>
