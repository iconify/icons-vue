<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rlxixzbtj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rlxixzbtj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide:rugby-ball" /></template>
