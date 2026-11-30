<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yjvbjm8vd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yjvbjm8vd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:linux-foundation-logo" /></template>
