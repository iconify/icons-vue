<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m32e1843o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m32e1843o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-bottom-outline" /></template>
