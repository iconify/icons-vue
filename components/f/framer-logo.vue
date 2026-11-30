<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sgda9twgk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sgda9twgk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:framer-logo" /></template>
