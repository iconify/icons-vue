<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k0rrui8xl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k0rrui8xl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:truck" /></template>
