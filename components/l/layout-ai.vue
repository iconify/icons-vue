<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l6-vcvbae.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l6-vcvbae"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:layout-ai" /></template>
