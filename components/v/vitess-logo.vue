<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z7zia67xl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z7zia67xl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vitess-logo" /></template>
