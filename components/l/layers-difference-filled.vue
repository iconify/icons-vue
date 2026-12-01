<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jxrxvg4_s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jxrxvg4_s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:layers-difference-filled" /></template>
