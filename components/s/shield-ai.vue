<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bx91c5b6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bx91c5b6b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:shield-ai" /></template>
