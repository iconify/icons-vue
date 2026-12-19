<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/flz25bfaf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="flz25bfaf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:emoji-neutral" /></template>
