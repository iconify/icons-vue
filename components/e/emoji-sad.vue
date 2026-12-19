<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lphy6tham.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lphy6tham"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emoji-sad" /></template>
