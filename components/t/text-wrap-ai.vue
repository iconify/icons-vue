<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t-85iu_4y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t-85iu_4y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:text-wrap-ai" /></template>
