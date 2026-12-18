<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a6fdhcaea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a6fdhcaea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:x" /></template>
