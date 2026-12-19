<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qz7a_tbfa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qz7a_tbfa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:cloud-arrow-up-center" /></template>
