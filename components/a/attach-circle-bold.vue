<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c8e2fdc7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c8e2fdc7x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:attach-circle-bold" /></template>
