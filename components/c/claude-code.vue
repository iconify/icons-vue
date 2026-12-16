<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zphv998xq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zphv998xq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:claude-code" /></template>
