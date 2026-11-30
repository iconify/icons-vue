<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dryn6bcwq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dryn6bcwq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:payload-cms-logo" /></template>
