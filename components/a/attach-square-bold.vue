<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n_-ci0baa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n_-ci0baa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:attach-square-bold" /></template>
