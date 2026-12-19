<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hy6u8yszg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hy6u8yszg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-branch-minus" /></template>
