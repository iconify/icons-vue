<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f6aiezb1o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f6aiezb1o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:smartphone-5" /></template>
