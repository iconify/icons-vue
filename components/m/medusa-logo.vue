<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zzi45ubjj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zzi45ubjj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:medusa-logo" /></template>
