<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/omofmb5uf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="omofmb5uf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-right-3-bold" /></template>
