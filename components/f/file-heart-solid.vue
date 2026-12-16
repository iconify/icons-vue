<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e7s5jsbgk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e7s5jsbgk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-heart-solid" /></template>
