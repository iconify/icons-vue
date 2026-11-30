<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/is1hyxbgx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="is1hyxbgx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:bone" /></template>
